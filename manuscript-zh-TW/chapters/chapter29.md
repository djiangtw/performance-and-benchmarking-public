# 第二十九章：Edge AI 效能分析

**Part VII: AI/HPC 篇**

---

> "The future of AI is at the edge."
> — Pete Warden

## 當雲端不是選項

Elena 正在開發一款使用 AI 將語音從背景噪音中分離的助聽器。演算法在實驗室裡運作得很漂亮——在配備 RTX 4090 的工作站上運行。

現在她必須讓它在一個指甲大小的裝置上運行，由比手錶電池還小的電池供電，計算能力比 1990 年代的計算器還弱。

「這個模型需要 50 GFLOPS，」她的訊號處理同事說，審視著規格。「晶片提供 0.5 GFLOPS。這是 100 倍的差距。」

「而且它需要即時運行，」Elena 補充道。「最大 15ms 延遲，否則使用者會注意到嘴唇動作和音訊之間的延遲。哦，電池還需要持續 16 小時。」

這就是 edge AI 的精髓：在資料中心 GPU 上運行的相同智慧，壓縮到以毫瓦運行的裝置中。這些限制看起來不可能，直到你意識到每個月有數百萬這樣的裝置出貨。

這一章探討 edge AI 的效能分析——規則不同、限制殘酷、傳統以 GPU 為中心的思維會讓你誤入歧途。

---

## 不同的限制世界

Edge AI 在對雲端工程師來說似乎荒謬的限制下運作：

| 資源 | 雲端 (A100 GPU) | 邊緣 (典型 MCU) | 比例 |
|-----|----------------|----------------|------|
| 記憶體 | 80 GB | 256 KB - 1 MB | 80,000 - 320,000x |
| 算力 | 312 TFLOPS | 1-100 MOPS | 3M - 300M x |
| 功耗 | 400W | 10mW - 1W | 400 - 40,000x |
| 成本 | $10,000+ | $1 - $10 | 1,000 - 10,000x |

這是每個維度上 6-9 個數量級的差異。在雲端有效的技術——更大的 batch sizes、更多參數、更高精度——根本不可能。

### Edge AI 的四個限制

**記憶體**：你的模型必須放得下。不是「大部分放得下」或「可以 swap 放下」。整個模型，加上 activations，加上輸入/輸出 buffers，必須放入可用的 RAM 和 Flash。沒有雲端可以 offload。

**功耗**：電池壽命比速度更重要。一個跑快 2 倍但消耗 3 倍能量的模型更糟，不是更好。熱限制限制了持續效能。

**延遲**：即時就是即時。100ms 延遲的助聽器無法使用。200ms 感知延遲的自動駕駛車輛是危險的。你需要低延遲和*一致*的延遲。

**成本**：當你出貨數百萬台時，每分錢都很重要。一個需要 $3 NPU 加速器的 $2 晶片比不需要的 $2.50 晶片貴兩倍。

### 設計約束

```text
Edge AI 的設計約束：

1. 記憶體
   - 模型必須放入有限的 RAM/Flash
   - 無法使用大型 KV Cache
   - 激活值記憶體受限

2. 功耗
   - 電池供電裝置
   - 熱設計限制
   - 能效比計算速度更重要

3. 延遲
   - 即時應用需求
   - 無法依賴雲端
   - 確定性延遲

4. 成本
   - 大規模部署
   - 每單位成本敏感
```

## TensorFlow Lite

TensorFlow Lite 是 Google 為行動和嵌入式裝置設計的輕量級推論框架。

### TFLite 架構

```text
┌─────────────────────────────────────────────────────────┐
│                    TensorFlow 模型                       │
├─────────────────────────────────────────────────────────┤
│                    TFLite Converter                      │
│  - 模型轉換                                              │
│  - 量化                                                  │
│  - 優化                                                  │
├─────────────────────────────────────────────────────────┤
│                    TFLite 模型 (.tflite)                 │
├─────────────────────────────────────────────────────────┤
│                    TFLite Interpreter                    │
│  - 輕量級 runtime                                        │
│  - 支援多種硬體                                          │
└─────────────────────────────────────────────────────────┘
```

### 模型轉換

```python
import tensorflow as tf

# 載入 SavedModel
converter = tf.lite.TFLiteConverter.from_saved_model("saved_model/")

# 基本轉換
tflite_model = converter.convert()

# 儲存
with open("model.tflite", "wb") as f:
    f.write(tflite_model)
```

### 量化選項

```python
# 動態範圍量化（最簡單）
converter.optimizations = [tf.lite.Optimize.DEFAULT]

# 全整數量化（需要代表性資料集）
def representative_dataset():
    for _ in range(100):
        yield [np.random.randn(1, 224, 224, 3).astype(np.float32)]

converter.optimizations = [tf.lite.Optimize.DEFAULT]
converter.representative_dataset = representative_dataset
converter.target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS_INT8]
converter.inference_input_type = tf.int8
converter.inference_output_type = tf.int8

# Float16 量化
converter.optimizations = [tf.lite.Optimize.DEFAULT]
converter.target_spec.supported_types = [tf.float16]
```

### 執行推論

```python
import numpy as np
import tensorflow as tf

# 載入模型
interpreter = tf.lite.Interpreter(model_path="model.tflite")
interpreter.allocate_tensors()

# 獲取輸入輸出資訊
input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()

# 設定輸入
input_data = np.random.randn(1, 224, 224, 3).astype(np.float32)
interpreter.set_tensor(input_details[0]['index'], input_data)

# 執行
interpreter.invoke()

# 獲取輸出
output = interpreter.get_tensor(output_details[0]['index'])
```

### TFLite Benchmark 工具

```bash
# 下載 benchmark 工具
# https://www.tensorflow.org/lite/performance/measurement

# 執行 benchmark
./benchmark_model \
    --graph=model.tflite \
    --num_threads=4 \
    --warmup_runs=10 \
    --num_runs=100

# 輸出範例：
# Inference (avg): 15.2 ms
# Inference (std): 1.3 ms
```

## TensorFlow Lite Micro

TFLite Micro 是為微控制器設計的超輕量級推論框架。

### 設計目標

```text
TFLite Micro 特點：

1. 極小的二進位大小
   - 核心 runtime < 20 KB
   - 無動態記憶體分配

2. 無作業系統依賴
   - 可在裸機運行
   - 支援 RTOS

3. 支援的硬體
   - ARM Cortex-M 系列
   - ESP32
   - 各種 MCU
```

### 記憶體模型

```text
TFLite Micro 記憶體佈局：

┌─────────────────────────────────────────────────────────┐
│                    模型資料 (Flash)                      │
│                    (唯讀，不佔 RAM)                      │
├─────────────────────────────────────────────────────────┤
│                    Tensor Arena (RAM)                    │
│  ┌─────────────────────────────────────────────────┐   │
│  │  輸入張量                                        │   │
│  ├─────────────────────────────────────────────────┤   │
│  │  中間激活值                                      │   │
│  ├─────────────────────────────────────────────────┤   │
│  │  輸出張量                                        │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘

Tensor Arena 大小需要預先配置
```

### 使用 TFLite Micro

```cpp
#include "tensorflow/lite/micro/micro_interpreter.h"
#include "tensorflow/lite/micro/micro_mutable_op_resolver.h"
#include "tensorflow/lite/schema/schema_generated.h"

// 模型資料（通常從 Flash 載入）
extern const unsigned char model_data[];

// Tensor Arena（需要根據模型調整大小）
constexpr int kTensorArenaSize = 10 * 1024;
uint8_t tensor_arena[kTensorArenaSize];

void setup() {
    // 載入模型
    const tflite::Model* model = tflite::GetModel(model_data);

    // 設定運算子
    static tflite::MicroMutableOpResolver<5> resolver;
    resolver.AddConv2D();
    resolver.AddMaxPool2D();
    resolver.AddFullyConnected();
    resolver.AddSoftmax();
    resolver.AddReshape();

    // 建立 interpreter
    static tflite::MicroInterpreter interpreter(
        model, resolver, tensor_arena, kTensorArenaSize);

    // 分配張量
    interpreter.AllocateTensors();

    // 獲取輸入張量
    TfLiteTensor* input = interpreter.input(0);

    // 設定輸入資料...

    // 執行推論
    interpreter.Invoke();

    // 獲取輸出
    TfLiteTensor* output = interpreter.output(0);
}
```

## MLPerf Tiny

MLPerf Tiny 是專為微控制器設計的 AI benchmark 標準。

### Benchmark 內容

```text
MLPerf Tiny Benchmarks：

Benchmark        模型              任務              輸入
─────────────────────────────────────────────────────────────
Visual Wake      MobileNet v1      影像分類          96×96 灰階
                 (0.25)            (人臉偵測)

Keyword Spot     DS-CNN            語音辨識          49×10 MFCC
                                   (關鍵字偵測)

Anomaly Detect   FC AutoEncoder    異常偵測          128 特徵
                                   (機器聲音)

Image Class      ResNet v1         影像分類          32×32 RGB
                                   (CIFAR-10)
```

### 效能指標

```text
MLPerf Tiny 指標：

1. Latency
   - 單次推論時間
   - 單位：毫秒

2. Throughput
   - 每秒推論次數
   - 單位：inferences/second

3. Energy
   - 每次推論的能量消耗
   - 單位：μJ/inference

4. Accuracy
   - 必須達到目標準確度
   - 例：Visual Wake Words > 80%
```

### 執行 MLPerf Tiny

```bash
# 1. 取得程式碼
git clone https://github.com/mlcommons/tiny.git
cd tiny

# 2. 選擇 benchmark
cd benchmark/training/visual_wake_words

# 3. 訓練模型（或使用預訓練）
python train.py

# 4. 量化
python quantize.py

# 5. 部署到目標硬體
# （取決於具體硬體）

# 6. 執行 benchmark
# （在目標硬體上）
```

### 典型結果

```text
MLPerf Tiny v1.0 結果範例：

硬體                    VWW Latency    KWS Latency    Energy
─────────────────────────────────────────────────────────────
STM32L4R5 (Cortex-M4)   250 ms         50 ms          1.2 mJ
MAX78000 (專用 NPU)      2.5 ms         0.5 ms         12 μJ
GAP9 (RISC-V + NPU)      5 ms           1 ms           25 μJ

專用 NPU 可以達到 100x 的效能提升
```

## 其他 Edge AI 框架

### ONNX Runtime Mobile

```text
特點：
  - ONNX 模型的行動版本
  - 支援 iOS 和 Android
  - 可選的 NNAPI/CoreML 加速
```

### PyTorch Mobile

```python
import torch
import torchvision

# 載入模型
model = torchvision.models.mobilenet_v2(pretrained=True)
model.eval()

# 轉換為 TorchScript
scripted_model = torch.jit.script(model)

# 優化
optimized_model = torch.utils.mobile_optimizer.optimize_for_mobile(
    scripted_model
)

# 儲存
optimized_model._save_for_lite_interpreter("model.ptl")
```

### Core ML (Apple)

```python
import coremltools as ct

# 從 PyTorch 轉換
model = ct.convert(
    traced_model,
    inputs=[ct.TensorType(shape=(1, 3, 224, 224))]
)

# 量化
model_fp16 = ct.models.neural_network.quantization_utils.quantize_weights(
    model, nbits=16
)

# 儲存
model_fp16.save("model.mlpackage")
```

### NNAPI (Android)

```text
Android Neural Networks API：

特點：
  - Android 8.1+ 內建
  - 硬體抽象層
  - 自動選擇最佳硬體（CPU/GPU/NPU）

使用方式：
  - TFLite 自動使用（如果可用）
  - ONNX Runtime 支援
  - 直接使用 NDK API
```

## Edge AI 效能分析

### 測量方法

```text
1. 延遲測量
   - 使用高精度計時器
   - 多次執行取平均
   - 注意 warm-up

2. 功耗測量
   - 硬體功耗計
   - 電流感測器
   - 軟體估算（不精確）

3. 記憶體測量
   - 靜態分析（模型大小）
   - 運行時監控（峰值 RAM）
```

### 延遲分析

```cpp
// ARM Cortex-M 上的延遲測量
#include "arm_math.h"

volatile uint32_t start_cycles, end_cycles;

// 使用 DWT Cycle Counter
CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
DWT->CYCCNT = 0;
DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;

// 測量
start_cycles = DWT->CYCCNT;
interpreter.Invoke();
end_cycles = DWT->CYCCNT;

uint32_t cycles = end_cycles - start_cycles;
float latency_ms = (float)cycles / SystemCoreClock * 1000.0f;
```

### 功耗分析

```text
功耗測量設置：

電源 ──┬── 電流感測器 ──┬── MCU
       │                │
       └── ADC ─────────┘

測量方法：
1. 基準功耗（idle）
2. 推論期間功耗
3. 計算差值

能量 = ∫ Power(t) dt
     ≈ Σ Power[i] × Δt
```

### 記憶體分析

```text
Edge AI 記憶體組成：

1. 模型權重
   - 通常存在 Flash
   - 量化可減少 2-4x

2. Tensor Arena
   - 激活值和中間結果
   - 需要在 RAM 中

3. 程式碼
   - Runtime 程式碼
   - 運算子實現

優化策略：
  - 量化減少權重大小
  - 運算子融合減少激活值
  - 選擇性包含運算子
```

## 優化策略

### 模型優化

```text
1. 量化
   - INT8 量化（4x 壓縮）
   - INT4 量化（8x 壓縮）
   - 混合精度

2. 剪枝
   - 移除不重要的權重
   - 結構化剪枝更適合硬體

3. 知識蒸餾
   - 用大模型訓練小模型
   - 保持精度的同時減小模型

4. 架構搜索
   - NAS 找到最佳架構
   - 針對目標硬體優化
```

### 硬體加速

```text
Edge AI 加速器：

1. NPU (Neural Processing Unit)
   - 專用矩陣運算單元
   - 例：Apple Neural Engine, Google Edge TPU

2. DSP (Digital Signal Processor)
   - 向量運算
   - 例：Qualcomm Hexagon

3. GPU (Mobile)
   - 通用平行計算
   - 例：Adreno, Mali

4. FPGA
   - 可程式化硬體
   - 適合客製化需求
```

## Kenji 的出貨日

在第一次失敗的 demo 六個月後，Kenji 的團隊出貨了他們的產品。

最終的模型與他們開始時完全不同。原來的 MobileNetV2 被替換成了一個自定義架構——更小、更快，專門為他們的硬體設計。他們用知識蒸餾來訓練它，用量化來縮小它，用仔細的 profiling 來優化每一層。

結果：在 $3 的 MCU 上 15 FPS inference，在目標任務上 94% 準確度。電池壽命：鈕扣電池 18 個月。

「雲端版本有 99% 準確度，」Kenji 承認。「我們損失了 5 個百分點。但我們獲得了更重要的東西：我們真的可以出貨。」

在發布派對上，他的經理問他學到了什麼。

「Edge AI 不是把雲端 AI 變小，」Kenji 說。「它是一個完全不同的學科。不同的限制、不同的工具、不同的 trade-offs。你不能只是縮小模型然後希望它能用。你必須從一開始就為邊緣設計。」

他停頓了一下。「還有，買一個好的電流表。你會需要的。」

**Edge AI 效能是所有約束碰撞的地方：計算、記憶體、功耗、延遲、準確度和成本。** 掌握它需要理解的不只是 ML，還有嵌入式系統、電力電子學，以及做出艱難 trade-offs 的藝術。這很有挑戰性——但當你出貨一個在成本低於一杯咖啡的裝置上運行 AI 的產品時，那是非常令人滿足的。

---

## Summary

Edge AI 效能分析需要考慮獨特的約束：

### 關鍵框架

- **TensorFlow Lite**: 行動裝置標準
- **TFLite Micro**: 微控制器
- **MLPerf Tiny**: 標準 benchmark
- **Core ML / NNAPI**: 平台特定加速

### 核心效能指標

- **Latency**: 推論時間
- **Energy**: 能量消耗
- **Memory**: RAM/Flash 使用
- **Accuracy**: 量化後的精度

### 主要優化策略

- 量化（INT8, INT4）
- 剪枝
- 知識蒸餾
- 硬體加速

### 實務測量方法

- Cycle counter（延遲）
- 電流感測器（功耗）
- 靜態分析 + 運行時監控（記憶體）
