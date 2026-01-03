# 第三十二章：Case Study: ML Inference Optimization

**Part VIII: 實戰案例篇**

---

> "Training is science. Inference is engineering."
> — 某 ML 工程師

## 那個「GPU 使用率只有 3%」的故事

我們部署了一個圖像分類服務，用 ResNet-50 模型。硬體是 NVIDIA A100 GPU——理論上 312 TFLOPS（TF32）。

但實測：每秒只能處理 50 張圖片。

A100 處理一張圖片的計算量約 8 GFLOPs。理論上：

```text
312 TFLOPS / 8 GFLOPs = 39,000 images/sec
```

我們只達到 50 images/sec。

**GPU 利用率：0.13%**

問題出在哪？

```text
1. 圖片從 CPU 傳到 GPU：~5ms
2. GPU 計算：~0.2ms
3. 結果從 GPU 傳回 CPU：~0.1ms
4. Python 開銷：~10ms
5. 圖片解碼（CPU）：~5ms
────────────────────────
總計：~20ms per image
```

GPU 計算只佔 1%。其他 99% 的時間在「餵資料」。

這就是 ML inference 優化的核心挑戰：**讓 GPU 保持忙碌**。

## ML Inference 的特殊性

### Training vs Inference

| 特性 | Training | Inference |
|------|----------|-----------|
| Batch size | 大（32-4096）| 小（1-64）|
| 延遲要求 | 不重要 | 關鍵 |
| 精度要求 | FP32/BF16 | 可以更低（INT8）|
| 頻率 | 一次 | 持續 |
| 優化目標 | Throughput | Latency + Throughput |

### 常見瓶頸

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Inference Pipeline                           │
├─────────┬──────────┬──────────┬──────────┬──────────┬──────────┤
│  Input  │ Preproc  │ H2D Copy │  Compute │ D2H Copy │ Postproc │
│  (I/O)  │  (CPU)   │  (PCIe)  │  (GPU)   │  (PCIe)  │  (CPU)   │
└─────────┴──────────┴──────────┴──────────┴──────────┴──────────┘

常見瓶頸：
1. I/O：讀取資料
2. CPU 預處理：解碼、resize、normalize
3. PCIe 傳輸：CPU ↔ GPU
4. GPU 計算：模型推理
5. CPU 後處理：NMS、解碼
```

## 測量工具

### NVIDIA Nsight Systems

```bash
# 記錄 profile
nsys profile -o report python inference.py

# 查看報告
nsys-ui report.nsys-rep
```

Nsight Systems 顯示：
- GPU kernel 執行時間
- CPU/GPU 同步點
- Memory copy（H2D/D2H）
- CUDA API 呼叫

### PyTorch Profiler

```python
import torch
from torch.profiler import profile, record_function, ProfilerActivity

with profile(
    activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA],
    record_shapes=True,
    profile_memory=True,
    with_stack=True
) as prof:
    for i in range(100):
        with record_function("inference"):
            output = model(input_tensor)

print(prof.key_averages().table(sort_by="cuda_time_total", row_limit=10))
```

```text
---------------------------------  -------  -------  -------  -------
                             Name  CPU Time CUDA Time  # Calls
---------------------------------  -------  -------  -------  -------
                        inference   15.2ms    0.8ms      100
                     aten::conv2d    2.1ms    0.3ms      500
                      aten::relu_    0.5ms    0.1ms      500
              aten::batch_norm    1.2ms    0.2ms      500
                   aten::linear    0.3ms    0.1ms      100
---------------------------------  -------  -------  -------  -------
```

### TensorRT Profiler

```python
import tensorrt as trt

# 建立 profiler
class SimpleProfiler(trt.IProfiler):
    def report_layer_time(self, layer_name, ms):
        print(f"{layer_name}: {ms:.3f} ms")

# 使用 profiler
context.profiler = SimpleProfiler()
context.execute_v2(bindings)
```

## 優化策略

### 優化 1：Batching

單一 inference 無法充分利用 GPU 的並行能力：

```python
# 原本：逐一處理
for image in images:
    result = model(image.unsqueeze(0))  # batch_size = 1

# 優化：批次處理
batch = torch.stack(images)  # batch_size = 32
results = model(batch)
```

Batching 的效果：

```text
Batch Size    Latency (ms)    Throughput (img/s)    GPU Util
─────────────────────────────────────────────────────────────
    1              5.2              192               15%
    8              8.1              988               45%
   32             18.5             1730               78%
  128             62.3             2055               92%
  256            118.7             2157               95%
```

Batch size 增加，throughput 增加，但 latency 也增加。

**Trade-off**：Latency vs Throughput

### 動態 Batching

等待多個請求，湊成一個 batch：

```python
import asyncio
from collections import deque

class DynamicBatcher:
    def __init__(self, model, max_batch=32, max_wait_ms=10):
        self.model = model
        self.max_batch = max_batch
        self.max_wait = max_wait_ms / 1000
        self.queue = deque()
        self.lock = asyncio.Lock()

    async def infer(self, input_tensor):
        future = asyncio.Future()

        async with self.lock:
            self.queue.append((input_tensor, future))

            if len(self.queue) >= self.max_batch:
                await self._process_batch()
            else:
                # 設定計時器
                asyncio.create_task(self._wait_and_process())

        return await future

    async def _wait_and_process(self):
        await asyncio.sleep(self.max_wait)
        async with self.lock:
            if self.queue:
                await self._process_batch()

    async def _process_batch(self):
        batch_items = []
        while self.queue and len(batch_items) < self.max_batch:
            batch_items.append(self.queue.popleft())

        inputs = torch.stack([item[0] for item in batch_items])
        outputs = self.model(inputs)

        for i, (_, future) in enumerate(batch_items):
            future.set_result(outputs[i])
```

### 優化 2：減少 CPU-GPU 資料傳輸

**使用 Pinned Memory**

```python
# 普通 memory → GPU：需要額外複製
tensor = torch.randn(batch_size, 3, 224, 224)
tensor_gpu = tensor.to('cuda')  # 慢

# Pinned memory → GPU：直接 DMA
tensor = torch.randn(batch_size, 3, 224, 224).pin_memory()
tensor_gpu = tensor.to('cuda', non_blocking=True)  # 快
```

**預先分配 GPU memory**

```python
# 避免反覆分配
class InferenceEngine:
    def __init__(self, model, batch_size, device='cuda'):
        self.model = model.to(device)
        # 預分配輸入 buffer
        self.input_buffer = torch.empty(
            batch_size, 3, 224, 224,
            device=device,
            dtype=torch.float16
        )

    def infer(self, images):
        # 複製到預分配的 buffer
        self.input_buffer.copy_(images)
        with torch.no_grad():
            return self.model(self.input_buffer)
```

**CUDA Streams 實現 Pipeline**

```python
# 使用多個 stream 實現 copy/compute 重疊
stream1 = torch.cuda.Stream()
stream2 = torch.cuda.Stream()

for i in range(n_batches):
    with torch.cuda.stream(stream1):
        # 複製下一個 batch
        next_input = inputs[i+1].to('cuda', non_blocking=True)

    with torch.cuda.stream(stream2):
        # 同時計算當前 batch
        output = model(current_input)

    torch.cuda.synchronize()
    current_input = next_input
```

### 優化 3：模型優化

**TensorRT 優化**

```python
import torch
import torch_tensorrt

model = torchvision.models.resnet50(pretrained=True).eval().cuda()

# 編譯為 TensorRT
trt_model = torch_tensorrt.compile(
    model,
    inputs=[torch_tensorrt.Input(
        shape=[32, 3, 224, 224],
        dtype=torch.float16
    )],
    enabled_precisions={torch.float16},
    workspace_size=1 << 30  # 1GB workspace
)

# 推理
output = trt_model(input_tensor)
```

TensorRT 優化包括：
- Layer fusion（合併多個運算）
- Kernel auto-tuning
- Precision calibration (FP16/INT8)
- Memory optimization

**ONNX Runtime**

```python
import onnxruntime as ort

# 匯出 ONNX
torch.onnx.export(model, dummy_input, "model.onnx")

# 建立 session
sess_options = ort.SessionOptions()
sess_options.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL

session = ort.InferenceSession(
    "model.onnx",
    sess_options,
    providers=['CUDAExecutionProvider', 'CPUExecutionProvider']
)

# 推理
outputs = session.run(None, {"input": input_numpy})
```

### 優化 4：量化（Quantization）

**FP32 → FP16**

```python
# PyTorch 自動混合精度
model = model.half()  # 轉換為 FP16
input_tensor = input_tensor.half()
output = model(input_tensor)
```

**FP32 → INT8（需要校準）**

```python
import torch.quantization as quant

# 準備量化
model.qconfig = quant.get_default_qconfig('fbgemm')
quant.prepare(model, inplace=True)

# 校準（用代表性資料）
with torch.no_grad():
    for data in calibration_loader:
        model(data)

# 轉換
quant.convert(model, inplace=True)
```

量化效果：

```text
Precision    Model Size    Latency    Accuracy Drop
───────────────────────────────────────────────────
FP32         98 MB         5.2 ms     baseline
FP16         49 MB         2.8 ms     ~0%
INT8         25 MB         1.5 ms     0.5-1%
```

### 優化 5：預處理優化

CPU 預處理常是瓶頸：

```python
# 原本：PIL + torchvision（慢）
from PIL import Image
from torchvision import transforms

transform = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                        std=[0.229, 0.224, 0.225])
])

image = Image.open("image.jpg")
tensor = transform(image)
```

**使用 NVIDIA DALI（GPU 預處理）**

```python
from nvidia.dali import pipeline_def, fn
import nvidia.dali.types as types

@pipeline_def
def image_pipeline():
    jpegs, labels = fn.readers.file(file_root="images/")
    images = fn.decoders.image(jpegs, device="mixed")  # GPU 解碼
    images = fn.resize(images, size=[256, 256])
    images = fn.crop(images, crop=[224, 224])
    images = fn.normalize(images,
                         mean=[0.485*255, 0.456*255, 0.406*255],
                         std=[0.229*255, 0.224*255, 0.225*255])
    return images, labels

pipe = image_pipeline(batch_size=32, num_threads=4, device_id=0)
pipe.build()
```

**使用 OpenCV + CUDA**

```python
import cv2

# 使用 CUDA 加速的 resize
gpu_image = cv2.cuda_GpuMat()
gpu_image.upload(image)
resized = cv2.cuda.resize(gpu_image, (224, 224))
```

### 優化 6：模型架構優化

**知識蒸餾（Knowledge Distillation）**

```python
# 用大模型（teacher）訓練小模型（student）
def distillation_loss(student_logits, teacher_logits, labels, T=4, alpha=0.5):
    soft_loss = F.kl_div(
        F.log_softmax(student_logits / T, dim=1),
        F.softmax(teacher_logits / T, dim=1),
        reduction='batchmean'
    ) * (T * T)

    hard_loss = F.cross_entropy(student_logits, labels)

    return alpha * soft_loss + (1 - alpha) * hard_loss
```

**使用更高效的架構**

```text
Model           Params    FLOPs     Top-1 Acc   Latency (A100)
───────────────────────────────────────────────────────────────
ResNet-50       25.6M     4.1G      76.1%       2.8 ms
ResNet-18       11.7M     1.8G      69.8%       1.2 ms
EfficientNet-B0  5.3M     0.4G      77.1%       1.5 ms
MobileNetV3      5.4M     0.2G      75.2%       0.8 ms
```

有時候，換個架構比優化現有模型更有效。

## LLM Inference 特殊優化

大語言模型有獨特的挑戰：

### Memory-bound 問題

```text
LLaMA-7B 參數：7B × 2 bytes (FP16) = 14 GB
A100 memory bandwidth: 2 TB/s
每次生成一個 token 需要讀取所有參數

理論最大速度：2000 GB/s ÷ 14 GB = 143 tokens/sec
實際上還有 KV cache 的讀寫
```

### KV Cache 優化

```python
# KV cache 佔用大量記憶體
# 序列長度 2048，batch 16，32 層，每層 hidden 4096
# KV cache size = 2 × 16 × 32 × 2048 × 4096 × 2 bytes = 8.6 GB

# 使用 PagedAttention (vLLM)
from vllm import LLM, SamplingParams

llm = LLM(model="meta-llama/Llama-2-7b-hf")
sampling_params = SamplingParams(temperature=0.8, max_tokens=100)
outputs = llm.generate(prompts, sampling_params)
```

### Speculative Decoding

用小模型「猜測」多個 token，大模型驗證：

```text
傳統：大模型生成 1 token → 驗證 → 生成下一個 → ...

Speculative：
1. 小模型快速生成 4 個 token
2. 大模型一次驗證這 4 個
3. 如果 3 個正確，節省 2 次大模型呼叫
```

### Continuous Batching

```python
# 傳統 batching：等所有序列完成
# 問題：短序列等長序列

# Continuous batching：序列完成就替換
class ContinuousBatcher:
    def __init__(self, model, max_batch=8):
        self.model = model
        self.active_sequences = []
        self.pending_requests = []

    def step(self):
        # 移除已完成的序列
        self.active_sequences = [
            s for s in self.active_sequences if not s.is_done
        ]

        # 填入新請求
        while len(self.active_sequences) < self.max_batch and self.pending_requests:
            self.active_sequences.append(self.pending_requests.pop(0))

        # 批次推理
        if self.active_sequences:
            self._run_batch()
```

## Benchmark

### 標準 Benchmark

**MLPerf Inference**

```bash
# 下載 MLPerf
git clone https://github.com/mlcommons/inference.git

# 執行 benchmark
cd inference/vision/classification_and_detection
./run_local.sh tf resnet50
```

MLPerf 報告格式：

```text
Scenario          Metric              Result
─────────────────────────────────────────────
Offline           Samples/sec         12345
Server            QPS                 8000
                  Latency P99         15.2 ms
SingleStream      Latency P90         5.1 ms
```

### 自訂 Benchmark

```python
import time
import torch
import numpy as np

def benchmark_inference(model, input_shape, n_warmup=50, n_iterations=200):
    device = next(model.parameters()).device
    dtype = next(model.parameters()).dtype

    # 建立輸入
    dummy_input = torch.randn(*input_shape, device=device, dtype=dtype)

    # Warmup
    for _ in range(n_warmup):
        with torch.no_grad():
            _ = model(dummy_input)
    torch.cuda.synchronize()

    # Benchmark
    latencies = []
    for _ in range(n_iterations):
        torch.cuda.synchronize()
        start = time.perf_counter()

        with torch.no_grad():
            _ = model(dummy_input)

        torch.cuda.synchronize()
        latencies.append((time.perf_counter() - start) * 1000)

    latencies = np.array(latencies)
    batch_size = input_shape[0]

    print(f"Batch size: {batch_size}")
    print(f"Latency (ms): mean={latencies.mean():.2f}, "
          f"std={latencies.std():.2f}, "
          f"p50={np.percentile(latencies, 50):.2f}, "
          f"p99={np.percentile(latencies, 99):.2f}")
    print(f"Throughput: {batch_size * 1000 / latencies.mean():.1f} samples/sec")
```

## 部署架構

### Triton Inference Server

```python
# model_repository/resnet50/config.pbtxt
name: "resnet50"
platform: "tensorrt_plan"
max_batch_size: 64

input [
  {
    name: "input"
    data_type: TYPE_FP16
    dims: [ 3, 224, 224 ]
  }
]

output [
  {
    name: "output"
    data_type: TYPE_FP16
    dims: [ 1000 ]
  }
]

dynamic_batching {
  preferred_batch_size: [ 8, 16, 32 ]
  max_queue_delay_microseconds: 5000
}

instance_group [
  {
    count: 2
    kind: KIND_GPU
  }
]
```

```bash
# 啟動 Triton
docker run --gpus all -p 8000:8000 -p 8001:8001 \
    -v $(pwd)/model_repository:/models \
    nvcr.io/nvidia/tritonserver:23.10-py3 \
    tritonserver --model-repository=/models
```

### 監控

```python
# Prometheus metrics from Triton
# GPU utilization
nvidia_smi_gpu_utilization_percentage

# Inference metrics
nv_inference_request_success
nv_inference_request_failure
nv_inference_queue_duration_us
nv_inference_compute_infer_duration_us
```

## Summary

**ML Inference 的挑戰**

```text
GPU 計算很快，但：
1. CPU-GPU 資料傳輸慢
2. CPU 預處理慢
3. 小 batch 無法充分利用 GPU
```

**優化策略**

| 問題 | 解法 |
|------|------|
| GPU 利用率低 | Batching、動態 batching |
| 資料傳輸慢 | Pinned memory、CUDA streams |
| 模型太大 | 量化（FP16/INT8）、蒸餾 |
| 預處理瓶頸 | DALI（GPU 預處理）|
| 框架開銷 | TensorRT、ONNX Runtime |

**LLM 特殊優化**

- KV cache 管理（PagedAttention）
- Speculative decoding
- Continuous batching

**工具**

- Profiling: Nsight Systems、PyTorch Profiler
- Runtime: TensorRT、ONNX Runtime、vLLM
- Serving: Triton Inference Server

**記住**

```text
理論 TFLOPS ≠ 實際效能

真正的瓶頸通常在：
1. 資料搬運
2. 記憶體頻寬
3. 軟體開銷

優化順序：
Pipeline → Batching → 量化 → 模型架構
```

