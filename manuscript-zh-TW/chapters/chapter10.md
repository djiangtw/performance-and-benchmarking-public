# 第十章：Performance Modeling

**Part III: 理論篇**

---

> "All models are wrong, but some are useful."
> — George Box

## 那個「理論上不可能」的優化

「這不可能。你的優化違反了 Amdahl's Law。」

這是 code review 時，資深工程師對我說的話。我宣稱把一個程式加速了 10 倍，但根據他的分析，可並行化的部分只有 50%，按照 Amdahl's Law，理論上限是 2 倍。

他是對的——如果我只是加了更多 thread。

但我做的不是平行化。我換了演算法，從 O(n²) 變成 O(n log n)。這不在 Amdahl's Law 的範疇。

這個經驗教會我兩件事：
1. Performance model 很有用，但要知道它的適用範圍
2. 有時候，跳出 model 的框架才能找到真正的突破

這一章，我們會學習效能工程中最重要的 performance models：

- **Amdahl's Law**：並行化的天花板
- **Gustafson's Law**：擴展的地平線
- **Universal Scalability Law**：現實世界的重力
- **Roofline Model**：Compute 或 Memory bound？
- **Little's Law**：系統的物理守恆
- **排隊理論**：為什麼 90% 利用率會崩潰

## Amdahl's Law：並行化的天花板

### 歷史背景

1967 年，傳奇計算機架構師 **Gene Amdahl** 在 AFIPS 春季聯合計算機會議上發表了一篇具有深遠影響的論文。當時的計算機產業正處於爭論：究竟應該投入資源開發「單個運算速度極快的處理器」，還是研究如何將多個「相對較慢的處理器」連結在一起？

Amdahl 指出，無論硬體如何擴展，程式中始終存在無法平行處理的**串行部分（Serial Part）**——例如 I/O 初始化、記憶體配置、或特定的邏輯相依性。這些串行部分將成為整個系統效能的「天花板」。

### 基本公式

假設程式有一部分可以並行化（比例 p），另一部分必須串行（比例 1-p）：

```text
Speedup = 1 / ((1 - p) + p/n)

其中：
- p = 可並行化的比例
- n = 處理器數量
- 1-p = 必須串行的比例
```

### 視覺化

```text
原始程式（單 thread）：
┌──────────────────────────────────────────┐
│ Serial (20%) │    Parallel (80%)         │
└──────────────────────────────────────────┘
Total: 100 單位時間

4 threads：
┌───────────┬──────────┐
│ Serial    │ Parallel │  Thread 1
│  (20%)    │  (20%)   │
└───────────┴──────────┘
            │  (20%)   │  Thread 2
            ├──────────┤
            │  (20%)   │  Thread 3
            ├──────────┤
            │  (20%)   │  Thread 4
            └──────────┘
Total: 20 + 20 = 40 單位時間
Speedup: 100/40 = 2.5×
```

### 實際計算

```python
def amdahl_speedup(p, n):
    """
    p: 可並行化比例 (0 to 1)
    n: 處理器數量
    """
    return 1 / ((1 - p) + p / n)

# 80% 可並行化
p = 0.8

print(f"1 processor:   {amdahl_speedup(p, 1):.2f}x")
print(f"2 processors:  {amdahl_speedup(p, 2):.2f}x")
print(f"4 processors:  {amdahl_speedup(p, 4):.2f}x")
print(f"8 processors:  {amdahl_speedup(p, 8):.2f}x")
print(f"16 processors: {amdahl_speedup(p, 16):.2f}x")
print(f"∞ processors:  {amdahl_speedup(p, 1000000):.2f}x")
```

```text
1 processor:   1.00x
2 processors:  1.67x
4 processors:  2.50x
8 processors:  3.33x
16 processors: 4.00x
∞ processors:  5.00x  ← 這就是天花板
```

### 殘酷的現實

| 可並行比例 | 理論最大加速 |
|------------|--------------|
| 50% | 2× |
| 75% | 4× |
| 90% | 10× |
| 95% | 20× |
| 99% | 100× |

即使 99% 的程式碼可以並行，最多也只能加速 100 倍。那 1% 的串行部分決定了上限。

### Amdahl's Law 的限制

**1. 假設工作量固定**

Amdahl's Law 假設總工作量不變。但現實中，更多資源可能意味著處理更大的問題（Gustafson's Law）。

**2. 忽略並行化 overhead**

實際上，增加 thread 會帶來：
- Thread 創建/銷毀成本
- 同步成本（mutex, barrier）
- Cache coherence 開銷
- False sharing

**3. 只考慮 CPU**

沒有考慮 memory bandwidth、I/O、network 等其他瓶頸。

### 真實系統的串行瓶頸

在實務中，串行瓶頸往往藏在細節裡：

- **Lock Contention**：即使有 128 個執行緒，如果都在爭搶同一個 `mutex`，等鎖的時間就是串行的
- **I/O 操作**：讀取磁碟或網路封包通常具有順序性
- **Memory Allocation**：頻繁呼叫 `malloc` 可能導致分配器內部的全域鎖爭用

如何測量程式的並行比例 p？通常採用實測法：測量不同核心數下的執行時間，反向擬合出 p 值。詳細的測量方法與 Python 擬合程式碼見附錄 H。

## Gustafson's Law：另一種觀點

Gustafson 提出不同的假設：處理器越多，我們解決更大的問題，而不是更快解決同樣的問題。

### 公式

```text
Speedup = (1 - p) + p × n

其中：
- p = 並行部分的比例
- n = 處理器數量
```

### 比較

```python
def gustafson_speedup(p, n):
    return (1 - p) + p * n

p = 0.8  # 80% 並行

print("Processors | Amdahl | Gustafson")
print("-" * 35)
for n in [1, 2, 4, 8, 16, 64]:
    a = amdahl_speedup(p, n)
    g = gustafson_speedup(p, n)
    print(f"{n:10} | {a:6.2f} | {g:6.2f}")
```

```text
Processors | Amdahl | Gustafson
-----------------------------------
         1 |   1.00 |   1.00
         2 |   1.67 |   1.80
         4 |   2.50 |   3.40
         8 |   3.33 |   6.60
        16 |   4.00 |  13.00
        64 |   4.71 |  51.40
```

Gustafson 的觀點：64 個處理器可以處理 51 倍大的問題。

### 什麼時候用哪個？

| 場景 | 適用的 Law | 關鍵指標 |
|------|-----------|----------|
| 固定大小的問題，要更快完成 | Amdahl | Strong Scaling |
| 固定時間，要處理更大的問題 | Gustafson | Weak Scaling |
| Real-time 系統（deadline 固定）| Amdahl | Latency |
| 科學計算（問題越大越好）| Gustafson | Throughput |
| UI 反應、單次函數優化 | Amdahl | Response Time |
| 大數據處理、AI 訓練 | Gustafson | Data Volume |

**實務建議**：如果客戶抱怨「App 啟動太慢」，用 Amdahl 找串行瓶頸；如果要求「同樣時間處理更多交易」，用 Gustafson 思考如何擴展。

## Universal Scalability Law：現實世界的重力

如果說 Amdahl's Law 是效能的「天花板」，Gustafson's Law 是「遠方的地平線」，那麼 **Universal Scalability Law (USL)** 就是現實世界中的「重力」——它解釋了為什麼有些系統在增加核心數後，效能不但沒有停滯，反而**倒退**。

### 為什麼 Amdahl 不夠用？

1993 年，Neil Gunther 提出 USL，動機是解決「負擴展（Negative Scaling）」現象。Amdahl 假設效能最終會趨於常數，但在真實的分散式系統中，我們常看到效能達到峰值後開始**下降**。

Amdahl 只考慮了「工作被序列化」的開銷，卻忽略了核心之間為了維持數據一致性而必須進行的「通訊與協調」。

### 公式與參數

```text
C(N) = N / (1 + σ(N-1) + κN(N-1))

其中：
- N = 處理器數量
- σ (sigma) = 競用係數 (Contention) - 等待同一資源的開銷
- κ (kappa) = 相干係數 (Coherence) - 維持一致性的通訊開銷
```

**關鍵洞見**：
- **σ 是線性的**：像 Amdahl 的串行部分，效能增長變緩後趨於平坦
- **κ 是二次方的**：N(N-1) 代表節點間的成對通訊，開銷**爆炸性增長**

### 三種 Scaling 行為

```text
Performance
    ^
    |        Linear (σ=0, κ=0)
    |       /
    |      /    Amdahl (κ=0)
    |     /   _______________
    |    /   /
    |   /   /   USL (σ>0, κ>0)
    |  /   /  /\
    | /   /  /  \  ← Retrograde!
    |/   /  /    \
    └────────────────────> N (cores)
```

當 κ > 0 時，系統會出現「Retrograde Behavior」——超過某個臨界點後，通訊開銷大於計算收益，效能開始下滑。

### 識別系統瓶頸

- **Contention-bound (σ 主導)**：曲線像斜坡慢慢變平。優化方向：減少鎖競爭、縮小 critical section
- **Coherence-bound (κ 主導)**：曲線像座山，有明顯頂峰後快速墜落。優化方向：減少跨節點通訊、避免 false sharing

### 實際應用

USL 最強大之處：只需少量測量點（例如 N=1,2,4,8），就能預測系統在 N=64 時的表現。

```python
# 最佳並行度
N_optimal = sqrt((1 - sigma) / kappa)
```

### 真實案例：Web Server 擴展

一個團隊對 API 伺服器在不同實例數下進行基準測試：

```text
實例數 │ 吞吐量 (req/s) │ 加速比
───────┼────────────────┼─────────
   1   │     1,000      │   1.0×
   2   │     1,850      │   1.85×
   4   │     3,200      │   3.2×
   8   │     4,800      │   4.8×
  16   │     5,600      │   5.6×
  32   │     4,200      │   4.2× ← 退化！
```

USL 擬合後：σ = 0.05, κ = 0.008

**診斷**：高 κ 表明是 coherence-bound——每個請求都要打到共享資料庫，造成跨實例協調開銷。最佳實例數為 √((1-0.05)/0.008) ≈ 11 個實例。

**解決方案**：增加讀取副本和快取層以減少資料庫往返。

### USL 限制

1. **假設同質節點**：所有處理器/節點必須相同
2. **穩態假設**：無法捕捉啟動階段的暫態行為
3. **單資源模型**：真實系統有多個瓶頸（CPU、記憶體、網路）
4. **擬合敏感性**：結果依賴測量品質，異常值會扭曲 σ 和 κ

詳細的 Python 擬合程式碼和案例研究見附錄 H。

## Roofline Model：找出瓶頸

Roofline Model 是 2008 年 UC Berkeley 提出的視覺化工具，用來分析程式是 compute-bound 還是 memory-bound。

### 核心概念

每個程式都有兩個特性：

1. **Operational Intensity (OI)**：每 byte 記憶體存取做多少運算
   ```text
   OI = FLOPs / Bytes moved
   ```

2. **Attainable Performance**：實際能達到的 FLOPS

系統有兩個限制：

1. **Peak Compute**：CPU 最大 FLOPS（水平線）
2. **Peak Memory Bandwidth**：記憶體頻寬限制（斜線）

### Roofline 圖

```text
Performance (GFLOPS)
     ^
     |                    __________________ Peak Compute (屋頂)
     |                   /← Ridge Point (轉折點)
     |                  /
     |                 /
     |                /  ← Memory Bandwidth (斜坡)
     |               /
     |              /
     |             /
     |            /
     |           /
     |──────────────────────────────────────> Operational Intensity
                                               (FLOPs/Byte)
```

### 計算範例

假設系統：
- Peak Compute: 100 GFLOPS
- Memory Bandwidth: 50 GB/s

```python
def roofline_performance(oi, peak_compute, bandwidth):
    """
    oi: Operational Intensity (FLOPs/Byte)
    peak_compute: Peak GFLOPS
    bandwidth: Memory bandwidth (GB/s)
    """
    memory_bound = oi * bandwidth  # GFLOPS
    return min(memory_bound, peak_compute)

peak = 100  # GFLOPS
bw = 50     # GB/s
ridge_point = peak / bw  # 2 FLOPs/Byte

print("Operational Intensity | Attainable GFLOPS | Bound")
print("-" * 55)
for oi in [0.1, 0.5, 1, 2, 4, 8, 16]:
    perf = roofline_performance(oi, peak, bw)
    bound = "Memory" if oi < ridge_point else "Compute"
    print(f"{oi:21.1f} | {perf:17.1f} | {bound}")
```

```text
Operational Intensity | Attainable GFLOPS | Bound
-------------------------------------------------------
                  0.1 |               5.0 | Memory
                  0.5 |              25.0 | Memory
                  1.0 |              50.0 | Memory
                  2.0 |             100.0 | Compute  ← Ridge Point
                  4.0 |             100.0 | Compute
                  8.0 |             100.0 | Compute
                 16.0 |             100.0 | Compute
```

### 真實範例

不同演算法的 Operational Intensity：

| 演算法 | OI (FLOPs/Byte) | 通常是... |
|--------|-----------------|-----------|
| STREAM copy | 0 | Memory-bound |
| SpMV (sparse) | 0.25 | Memory-bound |
| BLAS Level 1 | 0.25-0.5 | Memory-bound |
| Stencil | 0.5-1 | Memory-bound |
| BLAS Level 2 | 1-2 | Borderline |
| Dense GEMM | 高 | Compute-bound |
| FFT | 中等 | 看實作 |

### 使用 Roofline Model

**Step 1**: 測量你的程式

```c
// 計算 FLOPs（需要分析程式碼）
uint64_t flops = count_floating_point_operations();

// 測量記憶體存取（用 perf 或 PAPI）
uint64_t bytes = measure_memory_traffic();

double oi = (double)flops / bytes;
```

使用 perf：

```bash
# 測量 memory traffic
perf stat -e LLC-load-misses,LLC-store-misses ./my_program

# 每次 LLC miss 大約搬運一個 cache line (64 bytes)
# bytes ≈ (load_misses + store_misses) × 64
```

**Step 2**: 畫在 Roofline 上

**Step 3**: 決定優化方向

- 在斜坡上（memory-bound）→ 減少 memory access，改善 locality
- 在天花板下（compute-bound）→ SIMD、更好的演算法
- 離屋頂很遠 → 可能有其他問題（branch、latency）

### Cache-Aware Roofline Model (CARM)

傳統 Roofline 僅考慮 DRAM 頻寬，但現代處理器有多層快取。CARM 為每層記憶體畫出不同的屋頂線：

```text
Performance
    ^
    |  __________________________ L1 Peak (highest slope)
    | /_________________________ L2 Peak
    |//________________________ L3 Peak
    |||_______________________ DRAM Peak (lowest slope)
    |||/
    ||/
    |/
    └──────────────────────────> Operational Intensity
```

**診斷邏輯**：如果你的點落在 DRAM 斜線下，問題在 cache miss（優化 prefetching、data locality）；如果在 L1 附近但低於 compute peak，則算術密度不夠（考慮 loop fusion）。

### 多核 Roofline 考慮

- **Shared Bandwidth**：多核共用 DRAM 匯流排，總頻寬飽和更快
- **Ridge Point 右移**：計算峰值隨核心數線性增加，但頻寬不變，程式更容易進入 memory-bound 區域
- **NUMA 效應**：Local DRAM 頻寬遠高於 Remote DRAM，需分別標註

### Roofline 限制

1. **靜態視角**：無法捕捉相位行為——程式可能在某階段是 memory-bound，另一階段是 compute-bound
2. **假設完美重疊**：忽略延遲隱藏和亂序執行的限制
3. **單一瓶頸模型**：真實程式在不同 kernel 可能有混合 OI
4. **測量挑戰**：準確計算 FLOPs 和傳輸位元組需要細心的插樁

詳細的 CARM 分析與工具使用見附錄 H。

## Little's Law：系統的物理守恆

在效能工程的世界裡，有些規律是超越演算法、超越硬體架構的。Little's Law 就像物理學中的能量守恆，決定了系統運行的基本邊界。

1961 年，John Little 證明了在穩定系統中，三個核心指標存在恆等關係。

### 公式

```text
L = λ × W

其中：
- L = 系統中的平均項目數（in-flight requests）
- λ = 到達率（throughput）
- W = 平均等待時間（latency）
```

### 直覺理解

想像一家餐廳：

```text
餐廳裡有 30 人（L）
每分鐘有 10 人進來（λ）
每人平均待 3 分鐘（W）

L = λ × W
30 = 10 × 3 ✓
```

### 在電腦系統中的應用

**1. Memory System**

```text
Outstanding memory requests = Bandwidth × Latency

例如：
- Memory latency: 100 ns
- 需要的 bandwidth: 50 GB/s

Outstanding requests = 50 GB/s × 100 ns = 5000 bytes = 78 cache lines

如果 CPU 只能維持 16 個 outstanding requests，
實際 bandwidth = 16 × 64 bytes / 100 ns = 10.24 GB/s
```

這就是為什麼現代 CPU 需要深的 memory hierarchy 和 prefetcher。

**2. Network System**

```text
Bandwidth-Delay Product (BDP) = Bandwidth × RTT

例如跨太平洋連線：
- Bandwidth: 10 Gbps
- RTT: 150 ms

BDP = 10 Gbps × 150 ms = 1.5 Gb = 187.5 MB

TCP window 需要至少 187.5 MB 才能填滿管道
```

**3. Concurrent System**

```text
Throughput = Concurrency / Latency

例如 web server：
- 每個 request latency: 50 ms
- 想要 1000 requests/sec throughput

需要的 concurrency = 1000 × 0.05 = 50 concurrent requests
```

### 用 Little's Law 診斷問題

```python
def diagnose_with_littles_law(throughput, latency, concurrency):
    """
    給定三個數字中的兩個，推算第三個
    """
    expected_concurrency = throughput * latency

    print(f"Measured throughput:  {throughput} req/s")
    print(f"Measured latency:     {latency} s")
    print(f"Measured concurrency: {concurrency}")
    print(f"Expected concurrency: {expected_concurrency:.1f}")

    if concurrency < expected_concurrency * 0.8:
        print("→ System is underutilized. Add more load.")
    elif concurrency > expected_concurrency * 1.2:
        print("→ Queuing detected. Reduce load or add capacity.")
    else:
        print("→ System is balanced.")

# 範例：Web server 分析
diagnose_with_littles_law(
    throughput=800,      # 800 req/s
    latency=0.05,        # 50 ms
    concurrency=40       # 40 concurrent requests
)
```

```text
Measured throughput:  800 req/s
Measured latency:     0.05 s
Measured concurrency: 40
Expected concurrency: 40.0
→ System is balanced.
```

### 關鍵前提

Little's Law 之所以強大，是因為它對任務的分布、服務順序完全沒有假設。但必須滿足三個前提：

1. **系統必須穩定**：進入速率 = 離開速率。如果任務不斷積壓，公式失效
2. **長期平均**：描述平衡態，非瞬時突發值
3. **任務守恆**：任務不會無故消失（如丟包）或自我複製

**維度分析驗證**：`Throughput [任務/時間] × Latency [時間/任務] = [任務]`

### 當公式「失效」時的診斷價值

當實測數據不符合 L = λW 時，這通常指向：

- **實際並發 > 預期**：存在長尾請求拉高平均值，或資源洩漏（連線未關閉）
- **實際並發 < 預期**：吞吐量被高估，或任務被 batching 合併處理

Little's Law 是效能工程師的「Sanity Check」。詳細的數學證明、驗證方法與架構應用見附錄 H。

## 排隊理論基礎

如果 Little's Law 告訴我們系統的物理守恆，排隊理論則揭示了請求在等待處理時的動態變化。理解排隊理論能讓你明白為什麼系統在負載達到 90% 時會「突然崩潰」。

### M/M/1 模型

這是最基礎的排隊模型，假設 Poisson 到達、指數服務時間、單一服務器。

```text
關鍵公式：
- ρ = λ/μ (利用率，λ=到達率，μ=服務率)
- L = ρ/(1-ρ) (平均隊列長度)
- W = 1/(μ-λ) (平均等待時間)
```

**為什麼 90% 利用率時延遲爆炸？**

當 ρ → 1 時，1-ρ → 0，導致 W → ∞。任何微小的到達波動都會造成排隊積壓，後續請求的等待時間連鎖增長——這就是「曲棍球桿效應」。

### 實用經驗法則

1. **70% 準則**：延遲敏感型系統，建議 Utilization ≤ 70%
2. **延遲倍率**：50% 利用率時，等待時間是純處理時間的 2 倍；90% 時是 10 倍
3. **區分處理與等待**：如果回應時間變長但 Service Time 沒變，問題出在「排隊」

### 真實案例：資料庫連線池大小

一個服務連接 PostgreSQL，使用連線池。目前配置：

```text
- 到達率：500 queries/sec
- 平均查詢時間：10ms
- 目前連線池大小：10 連線
```

**使用 M/M/c 分析**：

```text
ρ = λ / (c × μ) = 500 / (10 × 100) = 0.5 per connection

10 個連線在 50% 平均利用率下，排隊機率可接受。
```

**但在尖峰時段**：

```text
尖峰到達率：800 queries/sec
ρ = 800 / (10 × 100) = 0.8 per connection

在 80% 利用率時，等待時間 ≈ 4× 服務時間 = 增加 40ms 延遲！
```

**解決方案**：增加連線池到 15 個連線：

```text
ρ = 800 / (15 × 100) = 0.53 per connection
等待時間降至 ~1.1× 服務時間 = 增加 11ms 延遲
```

詳細的 M/M/c 模型、Erlang C 公式與容量規劃見附錄 H。

## 綜合應用：找出真正的瓶頸

讓我們用一個例子來綜合應用這三個 model。

### 問題

你有一個 image processing pipeline：
- 讀取圖片 (I/O)
- 套用 filter (compute)
- 寫入結果 (I/O)

目前效能：100 images/sec
目標：500 images/sec

### 分析

**Step 1: Amdahl 分析**

先測量各階段時間：

```text
Read:   2 ms (20%)
Filter: 6 ms (60%)
Write:  2 ms (20%)
Total:  10 ms
```

如果只優化 Filter（並行化）：

```python
# Filter 佔 60%，即使無限並行
max_speedup = amdahl_speedup(0.6, float('inf'))
print(f"Max speedup: {max_speedup:.2f}x")  # 2.5x
```

2.5x 只能達到 250 images/sec，不夠。

**Step 2: Roofline 分析 Filter**

Filter 的特性：
- 每 pixel: 20 FLOPs
- 每 pixel: 讀 4 bytes, 寫 4 bytes = 8 bytes
- OI = 20/8 = 2.5 FLOPs/Byte

系統：
- Peak: 200 GFLOPS
- Bandwidth: 50 GB/s
- Ridge point: 4 FLOPs/Byte

OI = 2.5 < 4 → **Memory-bound**

優化方向：不是加更多 thread，而是改善 memory access pattern。

**Step 3: Little's Law 分析 I/O**

```text
Read throughput: 500 images/sec × 4 MB/image = 2 GB/s
Disk latency: 假設 SSD, 0.1 ms

Required queue depth = 2 GB/s × 0.1 ms = 200 KB ≈ 50 images

但我們只用 sync I/O（queue depth = 1）
```

問題找到了：I/O 沒有 pipeline，需要 async I/O。

### 解決方案

1. 用 async I/O，queue depth = 64
2. 改善 filter 的 cache locality（loop tiling）
3. 現在 filter 是 compute-bound，可以 SIMD 優化

結果：達到 600 images/sec。

## 常見陷阱

### 陷阱 1: 只看平均

```text
Bad:  "平均 latency 10ms，throughput 100/sec"
      Little's Law: L = 100 × 0.01 = 1

Good: "平均 latency 10ms，P99 latency 500ms"
      這個 P99 可能造成問題
```

### 陷阱 2: 忽略 model 的假設

Amdahl's Law 假設：
- 工作量固定
- 沒有並行化 overhead
- 完美並行（沒有同步等待）

現實中這些都不成立。

### 陷阱 3: 過度相信 Roofline

Roofline 說你的程式 memory-bound，但：
- 可能是因為 cache miss pattern 差
- 可能是因為 prefetcher 無法預測
- 可能是因為 false sharing

需要更深入的分析（perf、VTune）。

### 陷阱 4: 混淆 throughput 和 latency

```text
System A: 1000 req/s, 100ms latency
System B: 800 req/s, 10ms latency

哪個比較好？看你的需求。

Little's Law:
A: 1000 × 0.1 = 100 concurrent
B: 800 × 0.01 = 8 concurrent

A 需要更多資源維持那個 throughput
```

## 使用哪個 Model：決策指南

```text
                    ┌─────────────────────────────────┐
                    │   你的效能問題是什麼？          │
                    └────────────────┬────────────────┘
                                     │
        ┌────────────────────────────┼────────────────────────────┐
        ▼                            ▼                            ▼
┌───────────────────┐    ┌───────────────────┐    ┌───────────────────┐
│ 「加更多 core     │    │ 「我的程式是      │    │ 「為什麼延遲      │
│   有用嗎？」      │    │  compute 還是     │    │   這麼高？」      │
└─────────┬─────────┘    │  memory bound？」 │    └─────────┬─────────┘
          │              └─────────┬─────────┘              │
          ▼                        ▼                        ▼
┌───────────────────┐    ┌───────────────────┐    ┌───────────────────┐
│  Amdahl's Law     │    │  Roofline Model   │    │  Little's Law     │
│  (固定工作量)     │    │                   │    │  + 排隊理論       │
└─────────┬─────────┘    └───────────────────┘    └───────────────────┘
          │
          ▼ 高 N 時效能下降？
          │
┌─────────┴─────────┐
│  是               │ 否
│  ▼                │ ▼
│  USL              │ Gustafson
│  (找 σ, κ)        │ (擴展工作量)
└───────────────────┘
```

**快速參考**:

| 症狀 | Model | 關鍵指標 |
|------|-------|----------|
| 加 core 沒幫助 | Amdahl | 串行比例 (1-p) |
| 高 N 時效能下降 | USL | σ (競用), κ (相干) |
| 高 CPU 但還是慢 | Roofline | Operational Intensity |
| 尖峰時延遲飆升 | 排隊理論 | ρ (利用率) |
| Throughput × Latency 不對 | Little's Law | L = λ × W |

## Summary

六個 Performance Model，六種觀點：

**Amdahl's Law**

- 並行化的理論上限
- 串行部分決定天花板
- 用於判斷「加更多 core 有沒有用」

**Gustafson's Law**

- 更多資源 → 處理更大問題
- 比 Amdahl 樂觀
- 適用於可擴展的 workload

**Universal Scalability Law (USL)**

- 捕捉競用 (σ) 和相干 (κ) 開銷
- 預測更多節點時的效能退化
- 最佳並行度：N_opt = √((1-σ)/κ)

**Roofline Model**

- Compute-bound vs Memory-bound
- 視覺化效能瓶頸
- 指導優化方向

**Little's Law**

- L = λ × W
- 連接 throughput、latency、concurrency
- 診斷排隊和資源利用

**排隊理論 (M/M/1)**

- 解釋高利用率時的「曲棍球桿效應」
- 延遲敏感系統的 70% 準則
- Response time = Service time / (1 - utilization)

**使用建議**

1. 先用 Amdahl/Gustafson 評估並行化潛力
2. 當擴展出現退化時用 USL——識別 σ vs κ 瓶頸
3. 用 Roofline 判斷 compute vs memory bound
4. 用 Little's Law 分析 throughput/latency 關係
5. 用排隊理論理解利用率與延遲的權衡
6. 記住：所有 model 都是簡化，實際測量永遠是最終答案

