# 第二十四章：AI/ML Benchmarks

**Part VII: AI/HPC 篇**

---

> "In machine learning, the only benchmark that matters is your production workload."
> — Unknown

## 那個什麼都沒證明的 Benchmark

Linda 正在為公司的 inference 基礎設施評估 AI 加速器晶片。供應商 A 號稱「500 TOPS」，供應商 B 號稱「450 TOPS」。簡單的決定，對吧？選數字大的。

她在兩塊晶片上跑了自己實際的 workload——一個基於 BERT 的文字分類器。結果「較小」TOPS 的供應商 B 快了 40%。

「這怎麼可能？」她問供應商 A 的 sales engineer。

他不自在地移動了一下。「嗯，我們的 500 TOPS 是 INT4 精度。你的模型用 FP16。而且我們的數字是 batch size 256——你跑的是 batch size 1。另外，那是 peak 理論吞吐量。sustained 效能取決於...」

Linda 打斷他。「所以你們 datasheet 上的數字對我的使用場景來說基本上沒有意義？」

「我不會說*沒有意義*...」

這就是 AI benchmark 的根本問題。不像傳統軟體「更快」有明確的含義，AI 效能取決於模型架構、精度、batch size、優化程度，以及其他十幾個因素。規格相同的兩塊晶片在實際 workload 上可能有 3 倍的效能差異。

## 為什麼 AI Benchmarking 不一樣

AI 效能評估比傳統軟體更複雜，有三個根本原因：

**1. 「正確」不是二元的**

當排序演算法產生 `[1, 3, 2, 4, 5]`，那就是錯的。句點。但當圖像分類器達到 76.3% 準確度而不是 78.1%，這可以接受嗎？取決於應用場景、成本節省、延遲需求。傳統 benchmark 在固定正確性下測量速度。AI benchmark 必須在速度-準確度的權衡中導航。

**2. 效能和準確度相互糾纏**

量化——以較低精度運行模型——使 inference 更快但準確度稍微降低：

| 精度 | 相對速度 | 典型準確度損失 |
|-----|---------|--------------|
| FP32 | 1.0x | 0%（基準）|
| FP16 | ~2.0x | -0.1% |
| INT8 | ~2.5x | -0.5% |
| INT4 | ~4.0x | -2.0% |

只報告速度的 benchmark 是不完整的。只報告準確度的 benchmark 忽略了實際限制。

**3. 硬體多樣性造成比較噩夢**

同一個 PyTorch 模型可以跑在 CPU、NVIDIA GPU、AMD GPU、Google TPU、Apple Neural Engine、Qualcomm NPU、Intel Gaudi，以及數十種客製 ASIC 上。每個平台有不同的優化路徑、不同的支援運算、不同的精度格式。「蘋果對蘋果」的比較需要精心控制的方法論。

## MLPerf：業界標準

**MLPerf** 是由 MLCommons 組織維護的 AI benchmark 標準，目標是提供可比較、可重現的效能測量。

### MLPerf 的組成

```text
MLPerf 家族：
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  MLPerf Training    ← 訓練時間                          │
│  MLPerf Inference   ← 推論延遲/吞吐量                    │
│  MLPerf HPC         ← 科學計算 ML                       │
│  MLPerf Tiny        ← 嵌入式/MCU                        │
│  MLPerf Mobile      ← 手機裝置                          │
│  MLPerf Storage     ← 儲存系統                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### MLPerf Training

測量「從隨機初始化到達目標準確度的時間」。

```text
Benchmark        模型              資料集          目標準確度
─────────────────────────────────────────────────────────────
ResNet           ResNet-50 v1.5    ImageNet        75.9% Top-1
RetinaNet        RetinaNet         COCO            34.0% mAP
BERT             BERT-Large        Wikipedia       0.72 F1
DLRM             DLRM              Criteo          0.8025 AUC
3D U-Net         3D U-Net          KiTS19          0.908 Mean Dice
GPT-3            GPT-3 175B        C4              2.69 log perplexity
Stable Diffusion Stable Diffusion  LAION-400M     10.0 FID
```

### 結果格式

```text
典型結果：

系統：8x NVIDIA H100 SXM5
Benchmark：BERT-Large Training
時間：2.3 分鐘（達到 0.72 F1）

比較：
  DGX H100 (8 GPU):     2.3 min
  DGX A100 (8 GPU):     5.1 min
  Cloud TPU v4 (16):    3.8 min
```

### Closed vs Open Division

```text
Closed Division:
  - 必須使用指定的模型架構
  - 必須達到指定的準確度
  - 只能調整 batch size、learning rate 等
  - 目的：公平比較硬體效能

Open Division:
  - 可以修改模型架構
  - 可以使用不同的優化技術
  - 目的：展示創新方法
```

## MLPerf Inference

測量「部署場景下的推論效能」。

### 場景定義

```text
場景          描述                    主要指標
─────────────────────────────────────────────────────────
Server        併發請求，延遲約束      QPS (在延遲 SLO 內)
Offline       批次處理，無延遲約束    Throughput (samples/sec)
SingleStream  一次一個請求            Latency (ms)
MultiStream   多個獨立的串流          串流數量
```

### Server 場景詳解

```text
Server 場景模擬真實服務：

請求到達 → 排隊 → 處理 → 回應
              ↑
          延遲約束

SLO (Service Level Objective):
  - 例：99% 的請求必須在 15ms 內完成
  - 在滿足 SLO 的前提下，最大化 QPS
```

### Offline 場景詳解

```text
Offline 場景適合批次處理：

所有資料一次給定 → 處理 → 返回結果

沒有延遲約束，純粹測量吞吐量
適合：資料分析、離線推論
```

### 精度要求

```text
MLPerf Inference 對精度有嚴格要求：

模型              準確度要求
─────────────────────────────────
ResNet-50        76.46% ± 0.5%
BERT             90.874 F1 ± 0.1%
RetinaNet        37.1% mAP ± 0.5%

如果量化導致精度低於閾值，結果無效
```

## DeepBench

**DeepBench** 由 Baidu 開發，專注於測量 AI 工作負載的核心運算。

### 設計理念

不同於 MLPerf 測量完整模型，DeepBench 測量底層運算：

```text
MLPerf:       完整模型 (ResNet-50, BERT)
               ↓
DeepBench:    核心運算 (GEMM, Conv, RNN)
```

這種方法的優點：

- 更容易理解效能瓶頸
- 更容易跨平台比較
- 結果更穩定（不受模型實現影響）

### 測量項目

```text
1. GEMM (General Matrix Multiplication)
   - 矩陣大小：從小 (256×256) 到大 (4096×4096)
   - 精度：FP32, FP16, INT8
   - 模擬：全連接層、Attention

2. Convolution
   - 各種 kernel size (1×1, 3×3, 5×5)
   - Stride, padding 變化
   - 模擬：CNN 的卷積層

3. RNN (Recurrent Neural Networks)
   - LSTM, GRU
   - 不同 hidden size 和 sequence length
   - 模擬：序列模型

4. All-Reduce
   - 測量分散式訓練的通訊效能
   - 不同資料大小和 GPU 數量
```

### 典型結果

```text
NVIDIA A100 DeepBench 結果：

GEMM (4096×4096, FP16):
  Peak:      312 TFLOPS
  Achieved:  285 TFLOPS (91.3%)

Conv2D (3×3, 256 channels):
  Peak:      312 TFLOPS
  Achieved:  198 TFLOPS (63.5%)

原因：卷積需要更多的記憶體存取，無法達到純 GEMM 的效率
```

### 使用場景

```text
1. 硬體評估
   - 比較不同 GPU 的 GEMM 效能
   - 識別某硬體對特定操作的優化

2. 軟體優化
   - 測量不同 library 的效能 (cuBLAS, cuDNN, rocBLAS)
   - 驗證優化效果

3. 瓶頸分析
   - 如果模型慢，是 GEMM 還是其他操作的問題？
```

## 其他 AI Benchmarks

### AI Benchmark (ETH Zürich)

專為行動裝置設計的 AI 效能測試：

```text
特點：
- 針對手機 NPU 和 GPU
- 涵蓋多種 AI 任務
- 有 Android App 可直接測試

測試項目：
1. Image Classification (MobileNet, EfficientNet)
2. Object Detection (YOLO, SSD)
3. Image Segmentation
4. Face Recognition
5. Super Resolution
6. Language Models

結果格式：
  總分 + 各項分數
  可與其他裝置比較
```

### DAWNBench

由 Stanford 開發，關注「訓練到目標準確度的成本」：

```text
核心指標：
  Time-to-Accuracy
  Cost-to-Accuracy ($)

例如：
  「在 ImageNet 上達到 93% Top-5 準確度需要多少時間/多少錢？」

這個指標更貼近實際需求：
  - 不只是速度，還有成本
  - 考慮雲端運算的定價
```

### Geekbench ML

跨平台的消費者 AI benchmark：

```text
優點：
- 容易執行（下載 App 即可）
- 跨平台（Windows, macOS, iOS, Android）
- 結果資料庫方便比較

缺點：
- 不透明（不公開所有細節）
- 可能被針對性優化
- 不適合嚴肅的效能分析
```

## 執行 MLPerf 的實務指南

### 環境準備

```bash
# 1. 取得 MLPerf 程式碼
git clone https://github.com/mlcommons/inference.git
cd inference

# 2. 選擇 benchmark（以 ResNet-50 為例）
cd vision/classification_and_detection

# 3. 準備資料集
# ImageNet 驗證集（50,000 張圖片）
# 需要從官方下載

# 4. 安裝依賴
pip install -r requirements.txt
```

### 執行推論 benchmark

```bash
# SingleStream 場景（測量延遲）
python3 main.py --backend onnxruntime \
    --model resnet50 \
    --scenario SingleStream \
    --accuracy

# Server 場景（測量 QPS）
python3 main.py --backend onnxruntime \
    --model resnet50 \
    --scenario Server \
    --qps 100
```

### 結果解讀

```text
MLPerf Inference 結果範例：

TestScenario.SingleStream:
  qps: 156.25
  latency (ns): 6400000 (6.4 ms)

result summary:
  samples processed: 50000
  accuracy: 76.15%
  target accuracy: 76.46%

結果：延遲 6.4ms，準確度 76.15%（低於目標，需要調整）
```

### 常見問題

```text
1. 準確度未達標
   - 檢查量化設定
   - 可能需要 calibration
   - 某些優化犧牲了準確度

2. 效能不如預期
   - 確認 GPU 未被其他程序佔用
   - 檢查 batch size 設定
   - 可能需要特定的優化選項

3. 記憶體不足
   - 減少 batch size
   - 使用模型量化
   - 確認沒有記憶體洩漏
```

## 建立自己的 AI Benchmark

對於特定應用，可能需要自定義 benchmark：

### 設計原則

```text
1. 定義清楚的指標
   - Latency (P50, P95, P99)
   - Throughput (samples/sec)
   - 準確度（具體定義）
   - 資源使用（記憶體、功耗）

2. 可重現
   - 固定隨機種子
   - 記錄完整環境
   - 使用版本控制

3. 反映真實 workload
   - 使用實際資料分布
   - 模擬真實的請求模式
   - 考慮 batch 混合
```

### 基本框架

```python
import time
import numpy as np

class AIBenchmark:
    def __init__(self, model, config):
        self.model = model
        self.config = config
        self.latencies = []

    def warmup(self, iterations=10):
        """Warm-up 確保穩定狀態"""
        dummy_input = self.generate_input()
        for _ in range(iterations):
            self.model.predict(dummy_input)

    def run_latency_test(self, iterations=100):
        """測量單次推論延遲"""
        for _ in range(iterations):
            input_data = self.generate_input()

            start = time.perf_counter_ns()
            output = self.model.predict(input_data)
            end = time.perf_counter_ns()

            self.latencies.append(end - start)

        return self.analyze_latencies()

    def run_throughput_test(self, duration_seconds=60):
        """測量持續吞吐量"""
        count = 0
        start = time.time()

        while time.time() - start < duration_seconds:
            batch = self.generate_batch(self.config.batch_size)
            self.model.predict(batch)
            count += self.config.batch_size

        elapsed = time.time() - start
        return count / elapsed  # samples/second

    def analyze_latencies(self):
        """統計分析"""
        arr = np.array(self.latencies)
        return {
            'mean_ms': np.mean(arr) / 1e6,
            'p50_ms': np.percentile(arr, 50) / 1e6,
            'p95_ms': np.percentile(arr, 95) / 1e6,
            'p99_ms': np.percentile(arr, 99) / 1e6,
            'std_ms': np.std(arr) / 1e6,
        }
```

### 報告格式建議

```text
AI Benchmark Report
═══════════════════════════════════════════════════════════

Model: YOLOv8-Medium
Hardware: NVIDIA RTX 4090
Precision: FP16
Batch Size: 1

Latency Results (1000 iterations):
  Mean:   4.2 ms
  P50:    4.1 ms
  P95:    5.8 ms
  P99:    7.2 ms
  Std:    0.9 ms

Throughput (60 seconds):
  238 images/second

Accuracy (on validation set):
  mAP@0.5: 45.2%
  mAP@0.5:0.95: 33.1%

GPU Utilization: 85%
GPU Memory: 4.2 GB / 24 GB
Power: 280W average

Environment:
  CUDA: 12.2
  cuDNN: 8.9
  TensorRT: 8.6
  Driver: 535.86
  OS: Ubuntu 22.04
```

## Linda 學到的一課

Linda 最終做出了晶片選擇。不是供應商 A，也不是供應商 B。

她用自己實際的 production model 建立了自己的 benchmark，用自己實際的 batch size，用自己實際的精度需求。她測試了 P50、P95 和 P99 的延遲。她測量了負載下的功耗。她計算了每次 inference 的成本。

供應商 C，她原本因為公布的 TOPS 數字較低而忽略的，結果最適合她特定的 workload——每次 inference 的成本比 A 或 B 低 40%。

「公布的規格沒有錯，」她向團隊解釋。「它們只是沒有測量對我們重要的東西。在 batch size 256 下的 INT4 TOPS 是一個有效的指標——只是不是*我們*的指標。」

這個教訓是：**像 MLPerf 這樣的標準化 benchmark 提供了有價值的蘋果對蘋果比較，但最重要的 benchmark 永遠是反映你實際 production workload 的那個。**

---

## Summary

AI/ML Benchmarking 有其獨特的挑戰和方法：

### 主要 Benchmarks

- **MLPerf**: 業界標準，完整模型，嚴格規則
- **DeepBench**: 核心運算，底層效能分析
- **AI Benchmark**: 行動裝置，消費者導向
- **DAWNBench**: 成本導向，時間/金錢

### 關鍵考量

- 效能和準確度是 tradeoff
- 硬體多樣性使比較困難
- 需要明確的測量條件

### 選擇 Benchmark

- 硬體採購評估：MLPerf
- 底層優化分析：DeepBench
- 消費者比較：Geekbench ML / AI Benchmark
- 成本敏感場景：DAWNBench

### 自定義 Benchmark

- 定義清楚的指標
- 確保可重現性
- 反映真實 workload
- 報告完整環境
