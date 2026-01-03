# 第二十八章：ML Compiler 與 Runtime

**Part VII: AI/HPC 篇**

---

> "A compiler is a program that translates a program written in one language into a program written in another language."
> — Alfred Aho

## 憑空出現的 50 倍加速

Raj 正在為他的電腦視覺模型 benchmark 不同的 inference backends。模型很直接——一個用於圖像分類的 ResNet-50。他預期 backends 之間會有小差異，也許 10-20%。

用原生 PyTorch 的第一次運行：每張圖片 15ms。

用 TorchScript：12ms。適度的 20% 改進。

然後他試了 TensorRT：0.3ms。

Raj 盯著數字。快五十倍？他又跑了一次。同樣的結果。他檢查了準確度——在浮點容差範圍內相同。

「這怎麼可能？」他問他的同事 Ming，一位有 ML compiler 經驗的人。「同樣的模型。同樣的 GPU。同樣的輸入。」

Ming 笑了。「你剛發現了 ML compiler 存在的原因。PyTorch 是為靈活性和除錯設計的。它一次執行一個運算，每個運算之間都有 Python overhead。TensorRT 分析整個 graph，把運算融合在一起，選擇最佳的 kernel 實現，並預先分配所有記憶體。數學是相同的，但執行完全不同。」

「但為什麼不是每個人都用 TensorRT？」

「Trade-offs。TensorRT 編譯可能需要 20 分鐘。它不支援每個運算。它更難除錯。如果你的模型經常變化，重新編譯很痛苦。ML compiler 很強大，但它們不是免費的。」

這一章探討 ML compiler 的世界——它們如何達成戲劇性的加速，涉及什麼 trade-offs，以及如何 benchmark 使用它們的系統。

---

## 為什麼 ML Compiler 存在

當你在 PyTorch 或 TensorFlow 中訓練模型時，框架優先考慮靈活性。每個運算獨立 dispatch。梯度計算自動追蹤。你可以在任何點停止、檢查和修改執行。

這種靈活性對研究至關重要，但對 production inference 是災難性的。每一層抽象都增加 overhead。每次動態 dispatch 都增加延遲。你沒有使用的每個靈活性功能仍然在消耗你的資源。

ML compiler 彌合這個差距：它們接受高階模型描述，為特定硬體產生優化的程式碼，用效能換取靈活性 overhead 的消除。

### 它們隱藏的複雜性

考慮高效運行一個簡單的卷積神經網路需要什麼：

1. **運算融合**：Conv → BatchNorm → ReLU 序列應該作為單一融合 kernel 執行，而不是三個獨立的運算
2. **記憶體佈局**：tensor 應該存儲為 NCHW 還是 NHWC？不同硬體偏好不同佈局
3. **精度選擇**：哪些層可以用 FP16？哪些需要 FP32？量化應該在哪裡發生？
4. **Kernel 選擇**：對於 batch size 32 的 3×3 卷積，47 個可用 kernel 實現中哪個最快？
5. **記憶體規劃**：中間 activations 應該如何分配以最小化碎片？

### ML Compiler 的工作

```text
輸入：高階模型描述（PyTorch, TensorFlow, ONNX）
      ↓
┌─────────────────────────────────────────────────────────┐
│                    前端 (Frontend)                       │
│  - 解析模型                                              │
│  - 建立計算圖                                            │
│  - 類型推斷                                              │
└─────────────────────────────────────────────────────────┘
      ↓
┌─────────────────────────────────────────────────────────┐
│                    圖優化 (Graph Optimization)           │
│  - 運算子融合                                            │
│  - 常數折疊                                              │
│  - 死碼消除                                              │
│  - 佈局轉換                                              │
└─────────────────────────────────────────────────────────┘
      ↓
┌─────────────────────────────────────────────────────────┐
│                    後端 (Backend)                        │
│  - 硬體特定優化                                          │
│  - 記憶體規劃                                            │
│  - 程式碼生成                                            │
└─────────────────────────────────────────────────────────┘
      ↓
輸出：優化後的可執行程式
```

## TVM (Apache TVM)

TVM 是最知名的開源 ML Compiler 之一。

### TVM 架構

```text
┌─────────────────────────────────────────────────────────┐
│                    Relay (高階 IR)                       │
│  - 函數式 IR                                             │
│  - 支援動態形狀                                          │
│  - 圖級優化                                              │
├─────────────────────────────────────────────────────────┤
│                    TIR (Tensor IR)                       │
│  - 低階 IR                                               │
│  - 迴圈表示                                              │
│  - 硬體映射                                              │
├─────────────────────────────────────────────────────────┤
│                    Runtime                               │
│  - 跨平台執行                                            │
│  - 記憶體管理                                            │
│  - 設備抽象                                              │
└─────────────────────────────────────────────────────────┘
```

### 使用 TVM

```python
import tvm
from tvm import relay
import onnx

# 1. 載入 ONNX 模型
onnx_model = onnx.load("model.onnx")

# 2. 轉換為 Relay IR
mod, params = relay.frontend.from_onnx(onnx_model)

# 3. 設定目標硬體
target = tvm.target.Target("cuda")

# 4. 編譯
with tvm.transform.PassContext(opt_level=3):
    lib = relay.build(mod, target=target, params=params)

# 5. 執行
dev = tvm.cuda(0)
module = tvm.contrib.graph_executor.GraphModule(lib["default"](dev))
module.set_input("input", input_data)
module.run()
output = module.get_output(0)
```

### AutoTVM 和 AutoScheduler

TVM 的自動調優功能：

```python
from tvm import auto_scheduler

# 定義調優任務
tasks, task_weights = auto_scheduler.extract_tasks(
    mod, params, target
)

# 執行調優
tuner = auto_scheduler.TaskScheduler(tasks, task_weights)
tune_option = auto_scheduler.TuningOptions(
    num_measure_trials=1000,
    measure_callbacks=[auto_scheduler.RecordToFile("log.json")],
)
tuner.tune(tune_option)

# 使用調優結果編譯
with auto_scheduler.ApplyHistoryBest("log.json"):
    with tvm.transform.PassContext(opt_level=3):
        lib = relay.build(mod, target=target, params=params)
```

### TVM 效能分析

```python
# 使用 TVM 的 profiler
from tvm.contrib.debugger import debug_executor

# 建立 debug executor
debug_mod = debug_executor.create(
    lib.get_graph_json(),
    lib.get_lib(),
    dev
)

# 執行並收集時間
debug_mod.set_input("input", input_data)
debug_mod.run()

# 獲取每個運算子的時間
profile = debug_mod.profile()
print(profile)
```

## IREE (Intermediate Representation Execution Environment)

IREE 是 Google 開發的 ML Compiler，專注於效率和可移植性。

### IREE 特點

```text
設計目標：
  - 端到端編譯（從模型到二進位）
  - 輕量級 runtime
  - 支援多種硬體
  - 適合嵌入式和邊緣裝置

支援的輸入：
  - StableHLO
  - TOSA
  - ONNX（透過轉換）
  - PyTorch（透過 torch-mlir）
```

### IREE 架構

```text
┌─────────────────────────────────────────────────────────┐
│                    輸入 (StableHLO, TOSA)               │
├─────────────────────────────────────────────────────────┤
│                    IREE Compiler                        │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Flow Dialect (資料流表示)                       │   │
│  ├─────────────────────────────────────────────────┤   │
│  │  Stream Dialect (執行流表示)                     │   │
│  ├─────────────────────────────────────────────────┤   │
│  │  HAL Dialect (硬體抽象層)                        │   │
│  └─────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────┤
│                    IREE Runtime                         │
│  - 輕量級（< 1 MB）                                     │
│  - 無動態記憶體分配                                     │
│  - 支援多執行緒                                         │
└─────────────────────────────────────────────────────────┘
```

### 使用 IREE

```bash
# 1. 編譯模型
iree-compile \
    --iree-hal-target-backends=cuda \
    model.mlir \
    -o model.vmfb

# 2. 執行
iree-run-module \
    --module=model.vmfb \
    --device=cuda \
    --input="1x224x224x3xf32=@input.npy"
```

### IREE Python API

```python
import iree.compiler as ireec
import iree.runtime as ireert

# 編譯
compiled = ireec.compile_str(
    mlir_module,
    target_backends=["cuda"]
)

# 載入和執行
config = ireert.Config("cuda")
ctx = ireert.SystemContext(config=config)
vm_module = ireert.VmModule.from_flatbuffer(ctx.instance, compiled)
ctx.add_vm_module(vm_module)

# 呼叫函數
result = ctx.modules.module.main(input_data)
```

## ONNX Runtime

ONNX Runtime 是微軟開發的跨平台推論引擎。

### ONNX Runtime 特點

```text
優點：
  - 廣泛的硬體支援
  - 成熟穩定
  - 易於整合
  - 支援多種 Execution Provider

Execution Providers：
  - CPU (預設)
  - CUDA
  - TensorRT
  - DirectML
  - OpenVINO
  - CoreML
  - NNAPI
```

### 使用 ONNX Runtime

```python
import onnxruntime as ort
import numpy as np

# 建立 session
session = ort.InferenceSession(
    "model.onnx",
    providers=['CUDAExecutionProvider', 'CPUExecutionProvider']
)

# 準備輸入
input_name = session.get_inputs()[0].name
input_data = np.random.randn(1, 3, 224, 224).astype(np.float32)

# 執行推論
outputs = session.run(None, {input_name: input_data})
```

### ONNX Runtime 效能分析

```python
# 啟用 profiling
options = ort.SessionOptions()
options.enable_profiling = True

session = ort.InferenceSession("model.onnx", options)

# 執行
outputs = session.run(None, {input_name: input_data})

# 獲取 profile 檔案
profile_file = session.end_profiling()
print(f"Profile saved to: {profile_file}")

# 分析 profile（JSON 格式）
import json
with open(profile_file) as f:
    profile = json.load(f)

for event in profile:
    if event.get('cat') == 'Node':
        print(f"{event['name']}: {event['dur']} μs")
```

### ONNX Runtime 優化

```python
# 圖優化
options = ort.SessionOptions()
options.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL

# 執行緒設定
options.intra_op_num_threads = 4
options.inter_op_num_threads = 2

# 記憶體優化
options.enable_mem_pattern = True
options.enable_cpu_mem_arena = True

session = ort.InferenceSession("model.onnx", options)
```

## XLA (Accelerated Linear Algebra)

XLA 是 Google 開發的 ML Compiler，主要用於 TensorFlow 和 JAX。

### XLA 特點

```text
設計目標：
  - 自動優化 TensorFlow/JAX 程式
  - 支援 TPU
  - JIT 和 AOT 編譯

主要優化：
  - 運算子融合
  - 記憶體優化
  - 平行化
```

### 在 TensorFlow 中使用 XLA

```python
import tensorflow as tf

# 方法 1：使用 jit_compile
@tf.function(jit_compile=True)
def model_fn(x):
    return tf.nn.relu(tf.matmul(x, w) + b)

# 方法 2：全域啟用
tf.config.optimizer.set_jit(True)
```

### 在 JAX 中使用 XLA

```python
import jax
import jax.numpy as jnp

# JAX 預設使用 XLA
@jax.jit
def model_fn(x, w, b):
    return jax.nn.relu(jnp.dot(x, w) + b)

# 執行（自動編譯）
result = model_fn(x, w, b)
```

## 效能比較

### Benchmark 設定

```text
模型：ResNet-50
硬體：NVIDIA A100
Batch Size：1, 8, 32
精度：FP32, FP16
```

### 典型結果

```text
Framework/Compiler    Batch=1    Batch=8    Batch=32
─────────────────────────────────────────────────────
PyTorch (eager)       5.2 ms     8.1 ms     18.5 ms
PyTorch (compile)     3.8 ms     5.2 ms     12.1 ms
ONNX Runtime (CUDA)   3.5 ms     4.8 ms     11.2 ms
TensorRT              2.1 ms     3.2 ms     7.8 ms
TVM (tuned)           2.4 ms     3.5 ms     8.5 ms

注意：實際數值取決於具體配置
```

### 選擇指南

```text
場景                    建議
─────────────────────────────────────────────────────
快速原型                PyTorch eager
生產部署（NVIDIA）      TensorRT
跨平台部署              ONNX Runtime
邊緣裝置                TVM, IREE
TPU                     XLA (JAX)
研究/實驗               PyTorch compile
```

## 常見優化技術

### 運算子融合 (Operator Fusion)

```text
優化前：
  x = Conv(input)
  y = BatchNorm(x)
  z = ReLU(y)

  3 次記憶體讀寫

優化後：
  z = FusedConvBNReLU(input)

  1 次記憶體讀寫

效果：減少記憶體頻寬需求
```

### 常數折疊 (Constant Folding)

```text
優化前：
  a = Constant(2)
  b = Constant(3)
  c = Add(a, b)
  y = Mul(x, c)

優化後：
  y = Mul(x, 5)

效果：減少運行時計算
```

### 佈局轉換 (Layout Transformation)

```text
不同硬體偏好不同的資料佈局：

CPU:  NCHW (batch, channel, height, width)
GPU:  NCHW 或 NHWC
TPU:  NHWC

ML Compiler 自動插入必要的轉換
並嘗試最小化轉換次數
```

### 記憶體規劃 (Memory Planning)

```text
問題：
  中間結果需要記憶體
  如何最小化總記憶體使用？

解決：
  分析張量的生命週期
  重用不再需要的記憶體
  類似編譯器的暫存器分配
```

## 拯救專案的 Compiler

還記得 Aisha 的邊緣部署問題嗎？經過兩週的手動優化，她仍然離延遲目標差 40%。

然後她試了帶 auto-tuning 的 TVM。她讓它在代表性 workload 上跑了一整夜。

第二天早上，她有了一個達到延遲目標且還有餘裕的模型。Auto-tuner 找到了她永遠不會手動發現的優化——不尋常的 tile sizes、意想不到的運算融合模式、看起來反直覺但對她特定硬體完美運作的記憶體佈局。

「我花了兩週做 compiler 八小時就做完的事，」她承認。「而且它做得更好。」

但她也學到了限制。當她試圖在稍微不同的晶片變體上部署同一個模型時，auto-tuned 的 schedule 表現很差。她必須為新目標重新調優。

「ML compiler 不是魔法，」她總結道。「它們是用調優時間換取效能的工具。對於在已知硬體上的 production 部署，它們是無價的。對於跨多個目標的快速原型開發，它們可能會拖慢你。」

這個教訓是：**ML compiler 代表了我們思考優化方式的根本轉變——從手工專業知識到自動化搜索。但像任何工具一樣，知道何時使用它們與知道如何使用同樣重要。**

---

## Summary

ML Compiler 是現代 AI 部署的關鍵技術：

### 主要工具

- **TVM**: 開源，自動調優，跨平台
- **IREE**: 輕量級，適合邊緣裝置
- **ONNX Runtime**: 成熟穩定，易於整合
- **XLA**: TensorFlow/JAX 的後端

### 核心優化

- 運算子融合
- 常數折疊
- 佈局轉換
- 記憶體規劃

### 選擇考量

- 目標硬體
- 效能需求
- 開發效率
- 維護成本

### 效能分析

- 使用各框架的 profiling 工具
- 比較不同編譯器的效能
- 考慮調優時間 vs 效能提升
