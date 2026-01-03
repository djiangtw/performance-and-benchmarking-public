# 第二十七章：LLM 效能分析

**Part VII: AI/HPC 篇**

---

> "The best way to predict the future is to invent it."
> — Alan Kay

## 結巴聊天機器人之謎

Priya 的團隊部署了他們的 LLM 驅動客服聊天機器人。最初的 demo 進行得很順利——回應快速且連貫。但在 production 環境中，使用者開始抱怨。

「有時候要等很久才開始回應，」一張 support ticket 寫道。「然後當它開始時，文字是一陣一陣出來的——快一會兒，然後暫停，然後又快。」

Priya 看了看 metrics dashboard。平均回應延遲：2.3 秒。這看起來還好。但 P99 是 8.7 秒，而且使用者正在經歷 dashboard 無法捕捉的東西：*等待*的感覺。

她開始更仔細地 instrument。「慢啟動」問題很容易識別：長 prompts（使用者貼上整份文件）導致延長的 prefill 時間。但「結巴」是神秘的。tokens-per-second 指標看起來很穩定。

經過一週的調查，她找到了原因：KV cache 管理程式碼中的 garbage collection。大約每 50 個 tokens，系統就會暫停來清理舊的 cache entries。每次暫停只有 100ms，但使用者注意到這是不自然的猶豫。

「傳統的延遲指標無法捕捉這個，」她意識到。「LLM inference 不像 web request。使用者把它體驗為一場*對話*，而對話有節奏。」

這一章探討 LLM inference 的獨特效能特性——傳統 benchmarking 方法無法捕捉的特性。

---

## 為什麼 LLM Inference 不一樣

LLM inference 與傳統 AI inference 有根本性的不同，這影響效能分析的每個面向。

### 自迴歸生成：一次一個 Token

當你要求視覺模型分類一張圖片時，它在一次 forward pass 中產生答案。但當你要求 LLM 寫一段話時，它一次生成一個 token——每個 token 都需要一次完整的模型 forward pass。

```text
傳統 AI：  輸入 → 模型 → 完整輸出（一次 pass）

LLM 推論：輸入 → 模型 → Token 1
                 模型 → Token 2
                 模型 → Token 3
                  ...
                 模型 → Token N
```

100 個 token 的回應需要 100 次 forward passes。這從根本上改變了效能特性。

### 兩階段處理

```text
LLM 推論分為兩個階段：

┌─────────────────────────────────────────────────────────┐
│                    Prefill 階段                         │
│  - 處理整個輸入 prompt                                  │
│  - 平行處理所有 token                                   │
│  - 計算密集（Compute-bound）                            │
│  - 生成 KV Cache                                        │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                    Decode 階段                          │
│  - 逐個生成輸出 token                                   │
│  - 每次只處理 1 個 token                                │
│  - 記憶體密集（Memory-bound）                           │
│  - 讀取 KV Cache                                        │
└─────────────────────────────────────────────────────────┘
```

### 為什麼 Decode 是 Memory-bound

```text
Decode 階段的運算：

每生成一個 token：
  1. 讀取模型權重（數十 GB）
  2. 讀取 KV Cache（隨序列長度增長）
  3. 執行矩陣運算
  4. 寫入新的 KV Cache

問題：
  - 只處理 1 個 token
  - 但需要讀取整個模型
  - 計算量太小，無法攤銷記憶體存取成本

結果：
  - GPU 計算單元大部分時間在等待資料
  - 記憶體頻寬成為瓶頸
```

## 核心效能指標

### TTFT (Time To First Token)

```text
TTFT = 從收到請求到輸出第一個 token 的時間

組成：
  TTFT = 網路延遲 + 排隊時間 + Prefill 時間

影響因素：
  - Prompt 長度（主要）
  - 模型大小
  - 硬體效能
  - 系統負載

典型數值（7B 模型，單 GPU）：
  Prompt 100 tokens:   50-100 ms
  Prompt 1000 tokens:  200-500 ms
  Prompt 4000 tokens:  500-2000 ms
```

### TPS / Throughput

```text
TPS = Tokens Per Second（每秒生成的 token 數）

兩種定義：
  1. 單請求 TPS：單一請求的生成速度
  2. 系統 TPS：整個系統的總吞吐量

單請求 TPS（7B 模型，單 GPU）：
  FP16:  30-50 tokens/sec
  INT8:  50-80 tokens/sec
  INT4:  80-120 tokens/sec

系統 TPS（取決於 batch size）：
  Batch 1:   30-50 tokens/sec
  Batch 32:  500-1000 tokens/sec
  Batch 128: 1500-3000 tokens/sec
```

### TPOT (Time Per Output Token)

```text
TPOT = 生成每個輸出 token 的時間
     = 1 / 單請求 TPS

TPOT 決定使用者感知的「打字速度」

典型數值：
  快速（好的體驗）:  < 50 ms/token
  可接受:            50-100 ms/token
  慢（差的體驗）:    > 100 ms/token
```

### ITL (Inter-Token Latency)

```text
ITL = 連續兩個 token 之間的時間間隔

與 TPOT 的區別：
  - TPOT 是平均值
  - ITL 關注變異性

ITL 變異性來源：
  - Batch 動態調整
  - KV Cache 重組
  - 記憶體碎片化
  - 系統干擾
```

### 端到端延遲

```text
Total Latency = TTFT + (N × TPOT)

其中 N = 輸出 token 數

例如：
  TTFT = 100 ms
  TPOT = 30 ms
  N = 100 tokens

  Total = 100 + (100 × 30) = 3100 ms = 3.1 秒
```

## KV Cache

### 什麼是 KV Cache

KV Cache 是 LLM 推論中最重要的優化技術：

```text
Transformer Attention 計算：

Attention(Q, K, V) = softmax(QK^T / √d) × V

沒有 KV Cache：
  每生成一個 token，需要重新計算所有位置的 K 和 V

有 KV Cache：
  快取之前位置的 K 和 V
  只計算新 token 的 K 和 V
  大幅減少重複計算
```

### KV Cache 大小計算

```text
KV Cache 大小 = 2 × L × H × D × S × B × sizeof(dtype)

其中：
  2:  K 和 V 各一份
  L:  層數
  H:  注意力頭數
  D:  每頭維度
  S:  序列長度
  B:  Batch size
  sizeof(dtype): 資料類型大小（FP16 = 2 bytes）

例如 LLaMA-7B：
  L = 32, H = 32, D = 128, S = 2048, B = 1, FP16

  KV Cache = 2 × 32 × 32 × 128 × 2048 × 1 × 2
           = 1,073,741,824 bytes
           ≈ 1 GB

每增加一個 batch，KV Cache 增加 1 GB
```

### KV Cache 的記憶體壓力

```text
GPU 記憶體分配：

┌─────────────────────────────────────────────────────────┐
│                    模型權重                              │
│                    (固定大小)                            │
├─────────────────────────────────────────────────────────┤
│                    KV Cache                             │
│                    (隨 batch 和序列長度增長)             │
├─────────────────────────────────────────────────────────┤
│                    激活值                                │
│                    (計算過程中的中間結果)                │
├─────────────────────────────────────────────────────────┤
│                    其他                                  │
│                    (CUDA context, 碎片等)               │
└─────────────────────────────────────────────────────────┘

問題：
  - KV Cache 是動態的
  - 不同請求有不同的序列長度
  - 傳統分配方式造成碎片化
```

## vLLM 與 PagedAttention

### PagedAttention 原理

vLLM 引入的 PagedAttention 解決了 KV Cache 碎片化問題：

```text
傳統方式：
  為每個請求預分配最大序列長度的 KV Cache
  造成大量浪費

PagedAttention：
  將 KV Cache 分成固定大小的「頁」
  按需分配頁
  類似作業系統的虛擬記憶體

效果：
  - 記憶體利用率從 ~50% 提升到 ~95%
  - 可以服務更多併發請求
  - 支援更長的序列
```

### vLLM 架構

```text
vLLM 組件：

┌─────────────────────────────────────────────────────────┐
│                    API Server                           │
│                    (OpenAI 相容)                        │
├─────────────────────────────────────────────────────────┤
│                    Scheduler                            │
│                    (請求排程)                           │
├─────────────────────────────────────────────────────────┤
│                    Block Manager                        │
│                    (KV Cache 頁管理)                    │
├─────────────────────────────────────────────────────────┤
│                    Model Executor                       │
│                    (模型執行)                           │
└─────────────────────────────────────────────────────────┘
```

### 使用 vLLM

```bash
# 安裝
pip install vllm

# 啟動 API server
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-2-7b-hf \
    --tensor-parallel-size 1

# 使用 OpenAI 相容 API
curl http://localhost:8000/v1/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "meta-llama/Llama-2-7b-hf",
        "prompt": "Hello, world!",
        "max_tokens": 100
    }'
```

### vLLM 效能調優

```text
關鍵參數：

--gpu-memory-utilization 0.9
  GPU 記憶體使用比例（預設 0.9）

--max-num-seqs 256
  最大併發序列數

--max-num-batched-tokens 8192
  每個 iteration 的最大 token 數

--block-size 16
  KV Cache 頁大小

--swap-space 4
  CPU swap 空間（GB）
```

## 其他 LLM 推論框架

### TensorRT-LLM

NVIDIA 的高效能 LLM 推論框架：

```text
特點：
  - 深度優化的 CUDA kernel
  - 支援 Tensor Parallelism
  - 支援 In-flight Batching
  - 整合 Triton Inference Server

效能：
  通常比 vLLM 快 10-30%（取決於場景）
```

### Text Generation Inference (TGI)

Hugging Face 的推論框架：

```text
特點：
  - 易於使用
  - 支援多種模型
  - 內建 Continuous Batching
  - Docker 部署友好
```

### llama.cpp

CPU 和邊緣裝置的 LLM 推論：

```text
特點：
  - 純 C/C++ 實現
  - 支援量化（GGUF 格式）
  - 可在 CPU、Apple Silicon 運行
  - 低記憶體佔用
```

## LLM Benchmark 工具

### llmperf

```bash
# 安裝
pip install llmperf

# 執行 benchmark
python -m llmperf.benchmark \
    --model meta-llama/Llama-2-7b-hf \
    --num-prompts 100 \
    --max-tokens 100
```

### vLLM benchmark

```bash
# vLLM 內建 benchmark
python benchmarks/benchmark_throughput.py \
    --model meta-llama/Llama-2-7b-hf \
    --input-len 128 \
    --output-len 128 \
    --num-prompts 1000
```

### 自定義 Benchmark

```python
import time
import requests
import numpy as np

class LLMBenchmark:
    def __init__(self, endpoint, model):
        self.endpoint = endpoint
        self.model = model
        self.results = []

    def run_single_request(self, prompt, max_tokens):
        """測量單一請求的效能"""
        start = time.perf_counter()
        first_token_time = None
        tokens_received = 0

        # 使用 streaming
        response = requests.post(
            f"{self.endpoint}/v1/completions",
            json={
                "model": self.model,
                "prompt": prompt,
                "max_tokens": max_tokens,
                "stream": True
            },
            stream=True
        )

        for line in response.iter_lines():
            if line:
                tokens_received += 1
                if first_token_time is None:
                    first_token_time = time.perf_counter()

        end = time.perf_counter()

        ttft = first_token_time - start
        total_time = end - start
        tps = tokens_received / (end - first_token_time)

        return {
            'ttft': ttft,
            'total_time': total_time,
            'tokens': tokens_received,
            'tps': tps
        }

    def run_benchmark(self, prompts, max_tokens, concurrency=1):
        """執行完整 benchmark"""
        # 實現併發測試...
        pass

    def report(self):
        """生成報告"""
        ttfts = [r['ttft'] for r in self.results]
        tps_list = [r['tps'] for r in self.results]

        return {
            'ttft_p50': np.percentile(ttfts, 50),
            'ttft_p95': np.percentile(ttfts, 95),
            'ttft_p99': np.percentile(ttfts, 99),
            'tps_mean': np.mean(tps_list),
            'tps_std': np.std(tps_list),
        }
```

## 效能優化策略

### Batching 策略

```text
1. Static Batching
   - 固定 batch size
   - 等待 batch 填滿或超時
   - 簡單但效率低

2. Continuous Batching
   - 動態加入/移除請求
   - 不等待 batch 填滿
   - 更高的 GPU 利用率

3. In-flight Batching
   - 在 decode 過程中加入新請求
   - 最大化吞吐量
```

### 量化

```text
量化對 LLM 的影響：

精度      模型大小    記憶體頻寬    TPS 提升
─────────────────────────────────────────────
FP16      1.0x        1.0x          1.0x
INT8      0.5x        0.5x          ~1.5-2x
INT4      0.25x       0.25x         ~2-3x

注意：
  - Decode 是 memory-bound
  - 減少資料量直接提升效能
  - 但可能影響輸出品質
```

### Speculative Decoding

```text
原理：
  使用小模型「猜測」多個 token
  用大模型驗證
  如果猜對，一次接受多個 token

效果：
  - 可以提升 2-3x 的 TPS
  - 不影響輸出品質
  - 需要額外的小模型
```

## Priya 的 Dashboard，重新設計

經過調查後，Priya 為聊天機器人重建了監控 dashboard。新版本追蹤對使用者體驗真正重要的指標：

- **TTFT 分佈**（不只是平均值，而是 P50/P95/P99）
- **ITL 直方圖**（用來捕捉結巴）
- **KV cache 記憶體壓力**（用來預測 GC 何時會觸發）
- **Prefill 佇列深度**（用來預測 TTFT 尖峰）

她還添加了一個「流暢度分數」——一個自定義指標，即使平均 TPS 看起來正常，也會懲罰高 ITL 變異。

「舊的 dashboard 說一切都很好，」她告訴她的經理。「新的會在第一天就捕捉到結巴問題。」

她學到的教訓適用於 LLM 之外：**正確的指標取決於你試圖提供的使用者體驗。** 對於批次處理系統，平均吞吐量可能就夠了。對於互動式聊天機器人，你需要測量使用者實際感受到的——這意味著理解你 workload 的獨特特性。

LLM inference 不只是「參數更多的 AI inference」。它是一個根本不同的 workload，有自己的效能模型、自己的瓶頸、自己的指標。掌握這些，你就能建立不只在 benchmark 上表現好的系統——它們讓使用者*感覺*快。

---

## Summary

LLM 效能分析有其獨特的指標和挑戰：

### 核心指標

- **TTFT**: 首 token 延遲
- **TPS**: 生成速度
- **TPOT**: 每 token 時間
- **ITL**: token 間延遲

### 關鍵技術

- **KV Cache**: 避免重複計算
- **PagedAttention**: 解決記憶體碎片
- **Continuous Batching**: 提高吞吐量
- **Quantization**: 減少記憶體需求

### 推論框架

- **vLLM**: PagedAttention，高吞吐量
- **TensorRT-LLM**: NVIDIA 優化
- **TGI**: Hugging Face，易用
- **llama.cpp**: CPU/邊緣裝置

### 優化方向

- Prefill: 計算優化（Tensor Core）
- Decode: 記憶體優化（量化、KV Cache）
- 系統: Batching 策略
