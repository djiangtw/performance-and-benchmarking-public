# 第二十三章：效能指標的演變

**Part VII: AI/HPC 篇**

---

> "The metrics you optimize for determine the systems you build."
> — Anonymous

## 那場砸鍋的簡報

Marcus 花了三週時間對公司的新 AI 加速器做 benchmarking。他向高層簡報的投影片塞滿了資料：cache hit rate、branch prediction accuracy、IPC、memory bandwidth utilization。他對這份報告的詳盡程度感到自豪。

工程副總在五分鐘後打斷了他。「Marcus，資料很詳細，但我需要一個數字。跟我們現在用的 A100 比起來怎麼樣？」

Marcus 拉出他的 IPC 比較圖。「如您所見，我們的晶片達到 4.2 IPC，相比之下——」

「IPC？」副總皺了皺眉。「AI workload 沒人在講 IPC。我們的 TFLOPS 是多少？跑 Llama inference 每秒幾個 tokens？」

Marcus 盯著他的投影片。他花了幾週時間測量錯誤的東西。

那天晚上，Marcus 打電話給他的前同事 Sarah，她現在在一家頂尖的 AI 晶片新創公司。「我覺得自己像個白痴，」他承認。「我做 CPU 效能分析做了十五年。什麼時候一切都變了？」

Sarah 同情地笑了。「不只是你。整個產業經歷了一場指標革命。那些對編譯程式碼和運行資料庫很重要的數字，對訓練 transformers 來說幾乎毫無意義。讓我告訴你發生了什麼事。」

---

## 從 IPC 到 TOPS

二十年前，評估 CPU 效能的核心指標是 **IPC**（Instructions Per Cycle）。工程師們用它來比較不同微架構的效率。更高的 IPC 意味著處理器能在相同時間內執行更多指令——一個明確的「更好」指標。

但 Marcus 發現了許多工程師艱難學到的教訓：**在一個時代有效的指標，在另一個時代可能毫無意義**。

今天，如果你問一位 AI 工程師「這個 GPU 的 IPC 是多少」，他看你的眼神會像一位賽車手被問到他車子的杯架容量一樣。這不算錯——只是完全不相關。

現代 AI/HPC 使用完全不同的指標。CPU 用指令數來衡量，AI 加速器用運算數來衡量：

| 時代 | 主要指標 | 測量什麼 |
|-----|---------|---------|
| 1990s-2000s | IPC (Instructions Per Cycle) | 通用程式碼的 CPU 效率 |
| 2010s | GFLOPS (每秒十億浮點運算) | GPU 圖形運算和早期 ML |
| 2020s | TFLOPS/TOPS | 不同精度下的 AI 加速器吞吐量 |

**TFLOPS**（Tera Floating-point Operations Per Second）已經取代 IPC 成為主要指標。更進一步，**TOPS**（Tera Operations Per Second）被用於描述低精度運算（INT8、INT4）的效能，這些在 AI inference 中佔主導地位。

### 為什麼指標會演變？

這個變化反映了運算方式的幾個根本性轉變：

**1. 運算單元的向量化**

現代 GPU 和 AI 加速器的運算單元是高度向量化的。一條「指令」可能同時處理數百個運算：

```text
傳統 CPU:
  ADD r1, r2, r3    →  1 加法

Tensor Core (NVIDIA H100):
  MMA.F16           →  256 個 FP16 乘加運算
```

用 IPC 來描述後者是沒有意義的。

**2. 記憶體牆的影響**

當計算能力成長速度遠超記憶體頻寬時，「每秒能執行多少指令」變得不如「每秒能完成多少有效運算」重要。

**3. 工作負載的變化**

矩陣乘法（GEMM）成為 AI 工作負載的核心。這類運算的效能直接用 FLOPS 衡量更有意義。

## 指標演變對照表

以下是傳統指標到現代指標的演變對照：

| 傳統指標 | 現代指標 | 演變原因 |
| -------- | -------- | -------- |
| CPI / IPC | FLOPS / TOPS | 運算單元向量化，單指令多運算 |
| Memory Bandwidth | Roofline Model | 算力與頻寬的「比例」更重要 |
| Amdahl's Law | Communication-to-Computation | 通訊變成新的效能瓶頸 |
| Latency vs. Throughput | TTFT vs. TPS | LLM 賦予具體的業務意義 |
| Power (W) | Energy Efficiency (GFLOPS/W) | 追求「每一瓦能換多少算力」 |
| Code Compaction | Quantization | 減少資料搬運量與節省頻寬 |

讓我們逐一深入探討每個演變。

## CPI/IPC → FLOPS/TOPS

### 傳統：CPI 和 IPC

**CPI**（Cycles Per Instruction）和 **IPC**（Instructions Per Cycle）是互為倒數的指標：

```text
CPI = Total_Cycles / Total_Instructions
IPC = Total_Instructions / Total_Cycles = 1 / CPI
```

這些指標假設：

- 每條指令的「價值」大致相等
- 程式的效能與指令數成正比
- 微架構的改進體現在 IPC 的提升

### 現代：FLOPS 和 TOPS

**FLOPS**（Floating-point Operations Per Second）直接測量計算能力：

```text
GFLOPS = Floating_Point_Operations / Time / 10^9
TFLOPS = GFLOPS / 1000
```

**TOPS**（Tera Operations Per Second）用於整數運算，特別是低精度 AI 推論：

```text
TOPS = Operations / Time / 10^12
```

### 不同精度的 TOPS

現代 AI 加速器支援多種精度，每種精度的 TOPS 不同：

```text
NVIDIA H100 理論峰值：
┌────────────┬──────────────┐
│  精度      │   TOPS       │
├────────────┼──────────────┤
│  FP64      │   67 TFLOPS  │
│  FP32      │  134 TFLOPS  │
│  TF32      │  989 TFLOPS  │
│  FP16      │ 1979 TFLOPS  │
│  FP8       │ 3958 TFLOPS  │
│  INT8      │ 3958 TOPS    │
└────────────┴──────────────┘
```

**注意**：這些是理論峰值。實際效能通常是峰值的 50-80%，取決於工作負載的特性。

### Peak vs Sustained

報告 FLOPS 時必須區分：

- **Peak FLOPS**: 理論最大值，假設 100% 利用率
- **Sustained FLOPS**: 實際工作負載下能維持的效能

```text
典型比例：
  矩陣乘法 (GEMM):   70-95% of peak
  卷積 (Conv):       50-80% of peak
  注意力機制:        30-70% of peak
  記憶體密集操作:    10-30% of peak
```

### 如何測量

測量 FLOPS 的常見方法：

```c
// 簡單的 FLOPS 計算
double measure_gflops(int n, double time_seconds) {
    // 矩陣乘法: 2*n^3 浮點運算 (n^3 乘法 + n^3 加法)
    double flops = 2.0 * n * n * n;
    return flops / time_seconds / 1e9;
}
```

工具：

- **NVIDIA**: nvprof, Nsight Compute（報告達成的 FLOPS）
- **AMD**: rocprof
- **Intel**: VTune（報告 FLOP 計數）

## Memory Bandwidth → Roofline Model

### 傳統：Memory Bandwidth

早期評估記憶體效能的方式是直接測量頻寬：

```text
STREAM Triad 結果：
  CPU A:  50 GB/s
  CPU B:  80 GB/s
  結論：B 的記憶體效能比 A 好 60%
```

這個比較忽略了一個關鍵問題：**你的應用需要多少頻寬？**

如果你的應用是計算密集型（compute-bound），記憶體頻寬差異可能完全無關緊要。

### 現代：Roofline Model

**Roofline Model** 由 Williams, Waterman 和 Patterson 在 2009 年提出，它將計算能力和記憶體頻寬結合在一個統一的視覺化模型中。

核心概念是 **Arithmetic Intensity**（算術強度）：

```text
Arithmetic Intensity = FLOPs / Bytes_Accessed
                     = 每傳輸一個 byte 能做多少運算
```

Roofline 圖的構建：

```text
效能 (GFLOPS)
     ^
     |                    __________________ Peak Compute (屋頂)
     |                   /
     |                  /   ◄─── Compute Bound 區
     |                 /         (水平線 = 已達計算上限)
     |                /
     |               /  Ridge Point (轉折點)
     |              /
     |             /
     |            /  ◄─── Memory Bound 區
     |           /       效能隨運算強度線性成長
     |          /        (斜率 = 記憶體頻寬)
     |         /
     |        /
     |       /
     |      /
     |     /
     |────┴─────────────────────────────────────────> 運算強度
                                                       (FLOPs/Byte)
```

### 解讀 Roofline

兩條「屋頂」：

1. **水平線**：Peak Compute（計算上限）
2. **斜線**：Memory Bandwidth × AI（記憶體上限）

應用程式落在哪條線下方，就是該線的瓶頸：

```text
AI (FLOPs/Byte)  瓶頸        典型應用
──────────────────────────────────────────
    < 10         Memory      向量加法、STREAM
   10-50         邊界        稀疏矩陣、Conv2D
   50-200        邊界/計算   密集矩陣乘法
    > 200        Compute     高度優化的 GEMM
```

### Roofline 實例

以 NVIDIA A100 為例：

```text
A100 規格：
  Peak FP16:      312 TFLOPS
  HBM2 Bandwidth: 2039 GB/s

  Ridge Point = 312e12 / 2039e9 ≈ 153 FLOPs/Byte

這意味著：
  - 如果你的 kernel 有 AI < 153，你是 memory-bound
  - 如果 AI > 153，你是 compute-bound

典型 AI 值：
  GEMM (大矩陣):        50-500   → 可能 compute-bound
  Attention (LLM):      1-50     → 通常 memory-bound
  Elementwise ops:      0.25-2   → 嚴重 memory-bound
```

### 如何提高 Arithmetic Intensity

1. **Tiling**: 將資料切塊，增加資料重用
2. **Fusion**: 合併多個 kernel，減少記憶體往返
3. **Quantization**: 降低精度，減少資料量

```text
優化前後對比：

操作: 矩陣乘法 C = A × B

未優化:
  每次從 HBM 讀取 A, B，寫入 C
  AI ≈ 2N / (3 × element_size)

Tiled (使用 Shared Memory):
  從 HBM 讀取 tile，在 SRAM 中重用
  AI 大幅提升，取決於 tile 大小
```

## Amdahl's Law → Communication-to-Computation

### 傳統：Amdahl's Law

Amdahl's Law 描述了平行化的理論加速上限：

```text
Speedup = 1 / ((1 - P) + P/N)

其中：
  P = 可平行化的比例
  N = 處理器數量
```

即使 N → ∞，加速比也受限於 (1 - P)。

這個定律主要考慮 **單機多核心** 的情況。

### 現代：Communication-to-Computation Ratio

在分散式 AI 訓練中，新的瓶頸出現了：**通訊**。

```text
典型的資料平行訓練：

GPU 0 ─┬── Forward ──┬── Backward ──┬── AllReduce ──┐
GPU 1 ─┤             │              │               │
GPU 2 ─┤             │              │               │
GPU 3 ─┘             │              │               │
                     ▼              ▼               ▼
                 Compute         Compute       Communication
```

**AllReduce** 操作需要在所有 GPU 間同步梯度，這是主要的通訊瓶頸。

### Communication-to-Computation Ratio

```text
C2C Ratio = Communication_Time / Computation_Time

理想情況: C2C << 1 (通訊時間遠小於計算時間)
現實情況: C2C 隨著 GPU 數量增加而惡化
```

影響因素：

1. **模型大小**: 梯度越大，需要傳輸的資料越多
2. **Batch Size**: 較大的 batch 增加計算時間，改善 C2C
3. **網路頻寬**: InfiniBand vs Ethernet 差異巨大
4. **AllReduce 演算法**: Ring AllReduce, Hierarchical AllReduce

### 優化通訊的技術

```text
1. Gradient Compression
   - 只傳輸重要的梯度
   - 例：Top-K sparsification

2. Overlapping Communication and Computation
   - 在計算當前層的同時，傳輸前一層的梯度

3. Pipeline Parallelism
   - 將模型切分到不同 GPU
   - 減少同步點

4. Tensor Parallelism
   - 將單個層的運算分散到多個 GPU
   - 需要高頻寬互連
```

### Scaling Efficiency

```text
Strong Scaling Efficiency:
  效率 = (1-GPU Time) / (N-GPU Time × N) × 100%

典型數值（資料平行）：
  2 GPUs:   95-98%
  8 GPUs:   85-95%
  64 GPUs:  60-85%
  256 GPUs: 40-70%
```

## Latency vs. Throughput → TTFT vs. TPS

### 傳統：Latency 和 Throughput

這是兩個基本的效能指標：

- **Latency**: 完成單一請求的時間
- **Throughput**: 單位時間內完成的請求數

```text
傳統 Web 服務：
  Latency:    50ms (P99)
  Throughput: 10,000 requests/second
```

### 現代：LLM 的 TTFT 和 TPS

大型語言模型引入了新的效能指標，反映其獨特的工作方式：

**TTFT**（Time To First Token）：

```text
TTFT = 從收到請求到輸出第一個 token 的時間

影響 TTFT 的因素：
1. Prompt 長度（Prefill 階段）
2. KV Cache 生成時間
3. 模型載入時間（首次請求）
```

**TPS**（Tokens Per Second）或 **TP**：

```text
TPS = 每秒生成的 token 數（Decode 階段）

影響 TPS 的因素：
1. KV Cache 大小
2. Batch size
3. Memory bandwidth（通常是瓶頸）
```

### LLM 推論的兩個階段

```text
請求處理流程：

[輸入 Prompt] ──► [Prefill] ──► [Decode × N] ──► [完成]
                    ▼               ▼
                 TTFT            TPOT × N

其中：
  TTFT = Time To First Token
  TPOT = Time Per Output Token
  N = 輸出 token 數

總延遲 = TTFT + (N × TPOT)
```

### Prefill vs Decode 特性

```text
階段        特性              瓶頸
─────────────────────────────────────────
Prefill     平行處理 prompt   Compute-bound
            一次計算多個位置  利用 Tensor Core

Decode      自迴歸生成        Memory-bound
            每次只處理 1 個   需要讀取 KV Cache
            token
```

這解釋了為什麼：

- TTFT 隨 prompt 長度增加
- TPS 幾乎不受 prompt 長度影響
- Batch 處理能顯著提高整體 throughput

### ITL（Inter-Token Latency）

```text
ITL = 連續兩個 token 之間的時間

對於串流應用（如 ChatGPT）：
  使用者感知 = TTFT + ITL × output_length

ITL 變異性：
  - 理想：恆定的 ITL
  - 現實：可能有尖峰（GC、KV Cache 重組等）
```

## Power → Energy Efficiency

### 傳統：功耗（Watts）

早期評估系統時，功耗是一個「限制」而非「指標」：

```text
傳統思維：
  「這個 CPU 功耗是 100W，確保散熱足夠」
  「伺服器機房的電力容量是 XX kW」
```

功耗被視為需要「處理」的問題，而非需要「優化」的目標。

### 現代：Energy Efficiency

在兩個極端場景中，能效成為核心指標：

**1. 超大規模資料中心**

```text
訓練 GPT-4 規模的模型：
  - 數千張 GPU
  - 數 MW 的電力消耗
  - 電費成為主要成本之一

能效指標：GFLOPS/W, TOPS/W
```

**2. 邊緣裝置**

```text
手機/IoT 上的 AI 推論：
  - 電池容量有限
  - 熱設計功率 (TDP) 限制
  - 使用者體驗受發熱影響

能效指標：推論次數/mAh, TOPS/W
```

### GREEN500

TOP500 的姊妹榜單，按能效排名：

```text
GREEN500 排名指標：GFLOPS/W

2024 典型數值：
  Top 系統:    70+ GFLOPS/W
  一般 HPC:    30-50 GFLOPS/W
  傳統系統:    10-20 GFLOPS/W
```

### Energy Delay Product

評估「完成工作所需的能量」：

```text
EDP = Energy × Time = Power × Time²

為什麼用 EDP？
  - 單純看 Power 會偏好慢但低功耗的方案
  - 單純看 Time 會偏好快但高功耗的方案
  - EDP 平衡兩者

ED²P = Energy × Time² = Power × Time³
  - 更強調效能的權重
```

### 實務測量

```text
測量方法：

1. 軟體方式（估算）
   - Intel RAPL: /sys/class/powercap/
   - NVIDIA nvidia-smi --query-gpu=power.draw
   - AMD rocm-smi

2. 硬體方式（精確）
   - Power meter（插座級）
   - Shunt resistor + ADC（板級）
   - 專用功耗測量設備
```

## Code Compaction → Quantization

### 傳統：程式碼壓縮

嵌入式系統曾經非常關注 code size：

```text
考量：
  - Flash 容量有限（KB 級別）
  - 程式碼越小，I-cache 效率越高
  - 壓縮指令集：Thumb, RISC-V C extension
```

### 現代：量化（Quantization）

AI 領域的「壓縮」聚焦在模型權重和激活值：

```text
量化層級：
  FP32  → FP16  → BF16  → FP8  → INT8  → INT4

每降一級：
  - 資料量減半（或更多）
  - 記憶體頻寬需求減少
  - 計算吞吐量可能增加
  - 精度略有損失
```

### 量化的效能影響

```text
以 LLaMA-7B 為例：

精度      模型大小    Memory BW    推論速度
─────────────────────────────────────────────
FP32      28 GB       High         1.0x
FP16      14 GB       Medium       ~2.0x
INT8       7 GB       Low          ~2.5x
INT4       3.5 GB     Very Low     ~3.5x

注意：實際加速比取決於硬體支援
```

### 量化方法

```text
1. Post-Training Quantization (PTQ)
   - 訓練後量化
   - 簡單，可能有精度損失
   - 例：GPTQ, AWQ

2. Quantization-Aware Training (QAT)
   - 訓練時考慮量化
   - 精度更好，但需要重新訓練
   - 例：QLoRA

3. 混合精度
   - 不同層使用不同精度
   - 敏感層保持高精度
```

### 頻寬 vs 精度 Tradeoff

```text
Memory-bound 操作（如 LLM Decode）的關鍵洞察：

  效能 ≈ Memory_Bandwidth / Bytes_Per_Weight

  降低精度 → 減少 Bytes → 提高效能

  但有代價：
  - 精度損失可能影響輸出品質
  - 需要硬體支援低精度運算
  - 量化過程本身有成本
```

## 指標的選擇

### 不同場景的適用指標

```text
場景                主要指標           次要指標
──────────────────────────────────────────────────
HPC 科學計算        FLOPS, 擴展效率    能效
AI 訓練            Time-to-accuracy   成本, 能效
AI 推論            Latency, 吞吐量    能效, 成本
LLM 服務           TTFT, TPS          成本/token
邊緣 AI            能效 (TOPS/W)      延遲, 記憶體
嵌入式系統         確定性, 延遲       功耗, 記憶體
```

### 報告指標的最佳實踐

1. **明確定義**：說明指標的計算方法
2. **條件說明**：精度、batch size、硬體配置
3. **Peak vs Sustained**：區分理論值和實測值
4. **多維度**：不要只報告單一指標

```text
好的報告範例：

硬體：NVIDIA H100 (SXM5, 80GB)
模型：LLaMA-2-7B (FP16)
Batch Size：64

效能：
  - TTFT: 45ms (prompt 512 tokens)
  - TPS: 2,400 tokens/sec (decode)
  - 吞吐量: 150 requests/sec
  - 功耗: 650W (peak), 520W (average)
  - 能效: 4.6 tokens/sec/W
```

## 尾聲：Marcus 的第二次簡報

三週後，Marcus 向高層做了第二次簡報。這次，他的投影片講述了不同的故事：

「我們的晶片在 FP16 達到 847 TFLOPS，介於 A100 和 H100 之間。對於 Llama-70B inference 在 batch size 1 的情況下，我們測量到每秒 23 tokens——與 A100 相當。」

他展示了一張 Roofline 圖。「對於 decode-heavy 的工作負載，我們目前是 memory-bound，達到理論頻寬的 78%。對於 prefill-heavy 的工作負載，我們達到 peak compute 的 65%。」

副總點點頭。「現在我知道我們買的是什麼了。做得好。」

會後，Sarah 傳訊息給他：「聽說進行得很順利。有什麼不同了？」

Marcus 回覆：「我不再測量容易測的東西，而是測量重要的東西。」

這就是 AI/HPC 效能分析的第一課：**知道哪些指標對你的工作負載重要，因為正確的指標比一千個 benchmark 更有價值。**

---

## Summary

效能指標的演變反映了計算工作負載的根本變化：

### 從單一到多維

- 傳統：單一 IPC 或 MHz 就能說明效能
- 現代：需要多個指標的組合（FLOPS、頻寬、能效、延遲）

### 從絕對到相對

- 傳統：追求最高的絕對效能
- 現代：追求最佳的「比例」（Roofline、能效）

### 從硬體到應用

- 傳統：硬體規格決定效能
- 現代：應用特性（AI、C2C、TTFT）決定評估方式

### 關鍵指標演變

- **IPC → FLOPS/TOPS**：向量化運算
- **頻寬 → Roofline**：算力/頻寬比例
- **Amdahl → C2C**：通訊成為新瓶頸
- **Latency → TTFT**：LLM 特定指標
- **Power → Efficiency**：每瓦效能
- **Code Size → Quantization**：減少資料搬運
