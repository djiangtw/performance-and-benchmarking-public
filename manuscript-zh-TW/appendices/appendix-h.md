# 附錄 H：Performance Models 深入解析

---

> "In theory, theory and practice are the same. In practice, they are not."
> — Yogi Berra

本附錄提供第十章所介紹的 performance models 的詳細數學基礎、證明與進階應用。

## Little's Law：數學基礎

### 嚴謹推導

Little's Law 陳述：**L = λ × W**

其中：
- L = 系統中平均項目數
- λ = 到達率（吞吐量）
- W = 系統中平均停留時間（延遲）

**直覺比喻**

```text
想像一個高速公路收費站：
- 車輛到達率 (λ) = 100 輛/小時
- 每輛車通過時間 (W) = 0.1 小時
- 收費站內車輛數 (L) = 100 × 0.1 = 10 輛

這很合理：如果每輛車需要 0.1 小時通過，
每小時到達 100 輛，那麼任何時刻平均有 10 輛在系統中。
```

**形式化證明**

```text
考慮時間區間 T。
在 T 內：
- 到達任務數 = N = λ × T
- 每個任務平均停留時間 W
- 任務 j 對系統佔用貢獻時間 W_j

平均系統內項目數 (L)：
L = (1/T) × Σ [每個任務在系統內停留時間]
  = (1/T) × [所有任務的時間貢獻總和]

由於每個任務平均貢獻 W：
L ≈ (1/T) × (N × W)
  = (1/T) × (λ × T × W)
  = λ × W
```

### 在計算機系統中有效的原因

**1. 守恆原則**

```text
任務進入 → [ 處理系統 ] → 任務離開

守恆：tasks_in = tasks_out（穩態）
系統內項目 = 已進入但尚未離開的任務
```

**2. 時間平均 = 空間平均**

觀察系統時間 T：時間平均並發數等於任務中心視角的平均系統負載。

**3. 適用於所有排隊模型**

已數學證明適用於 M/M/1、M/M/c、M/G/1、G/G/c 等。

### 實際驗證

```python
def verify_littles_law(throughput, latency, measured_concurrency):
    """用測量數據驗證 Little's Law。"""
    expected = throughput * latency
    error = abs(measured_concurrency - expected) / expected

    print(f"吞吐量: {throughput:.1f}/s")
    print(f"延遲: {latency:.3f}s")
    print(f"預期並發: {expected:.1f}")
    print(f"測量並發: {measured_concurrency:.1f}")
    print(f"誤差: {error:.1%}")

    # 誤差 < 5% 表示系統穩定
    return error < 0.05

# 範例
verify_littles_law(150, 0.08, 11.8)
# 輸出: 誤差: 1.7% ✓
```

### 關鍵前提

| 前提 | 描述 |
|------|------|
| **系統穩定** | 輸入率 ≈ 輸出率（無無界隊列增長） |
| **長期平均** | 短期可能違反；長期收斂 |
| **任務守恆** | 每個進入的任務最終都會離開 |

### 反例（何時失效）

**反例 1：任務丟失**

```text
throughput_in = 100/s
throughput_out = 80/s  (20% 被丟棄)
latency = 0.1s

計算: 100 × 0.1 = 10
實際: 任務無界積累 → 公式失效
```

**反例 2：突發到達**

```text
1000 個任務瞬間到達
throughput = 1000/s (瞬時)
latency = 1s
計算: 1000 × 1 = 1000

但這是瞬時值，不是穩態平均
```

### 診斷價值

當測量值不符預期時：

| 情況 | 可能原因 |
|------|----------|
| **實際 > 預期** | 延遲被低估、任務卡住、記憶體洩漏 |
| **實際 < 預期** | 吞吐量被高估、並行處理、測量時間太短 |

---

## Amdahl's Law：延伸分析

### 數學推導

令 T 為單核心執行總時間，p 為可並行化比例。

1. 單核心執行時間：T_1 = T
2. 在 N 核心上，並行部分縮減為 (p×T)/N，串行部分保持 (1-p)×T
3. N 核心執行時間：T_N = (1-p)×T + (p×T)/N
4. 加速比 S = T_1 / T_N = 1 / ((1-p) + p/N)
5. 當 N → ∞：S_max = 1 / (1-p)

**若 p = 0.9（90% 可並行）：S_max = 10×**

### 測量並行比例 p

由於 p 難以從代碼推算，使用經驗擬合：

```python
import numpy as np
from scipy.optimize import curve_fit

def amdahl_model(n, p):
    """Amdahl's Law 模型。"""
    return 1 / ((1 - p) + p / n)

# 測量數據：核心數與對應加速比
n_data = np.array([1, 2, 4, 8, 16])
speedup_data = np.array([1.0, 1.85, 3.20, 4.80, 5.60])

# 擬合 p
params, _ = curve_fit(amdahl_model, n_data, speedup_data)
p_fitted = params[0]

print(f"擬合的並行比例 p = {p_fitted:.2%}")
print(f"理論最大加速比 = {1/(1-p_fitted):.2f}x")
```

### 真實世界串行瓶頸範例

| 瓶頸類型 | 範例 | 緩解方案 |
|----------|------|----------|
| **鎖競爭** | 全域 mutex 用於 logging | Lock-free queue, per-thread buffer |
| **I/O 序列化** | 順序讀取檔案 | Async I/O, memory-mapped file |
| **記憶體分配器** | malloc 全域鎖 | jemalloc, tcmalloc, arena allocator |
| **Kernel 瓶頸** | syscall 序列化 | io_uring, 批次操作 |

---

## Gustafson's Law：擴展加速比

### 數學推導

與 Amdahl 不同，Gustafson 從並行執行結果往回推。

1. 在 N 核心上，標準化執行時間 T_N = 1
2. 令 s 為此時間的串行比例，則並行比例 = 1-s
3. 在單核心上，串行部分仍需 s，但並行部分需要 N×(1-s)
4. 單核心時間：T_1 = s + N×(1-s)
5. 擴展加速比：S(N) = s + N×(1-s) = N - s×(N-1)

**結論**：只要 s 夠小，加速比隨 N 線性增長。

### Strong vs Weak Scaling

| Scaling 類型 | 定義 | 模型 | 指標 |
|--------------|------|------|------|
| **Strong Scaling** | 固定問題大小，增加資源 | Amdahl | 時間減少 |
| **Weak Scaling** | 問題隨資源增長 | Gustafson | 時間不變，問題更大 |

### 何時使用

**Amdahl 場景**:

- 使用者面向的延遲需求
- 即時約束
- 互動式應用

**Gustafson 場景**:

- 科學計算（更高解析度模擬）
- 大數據處理（同時間處理更多數據）
- 機器學習訓練（更大 batch）

---

## Universal Scalability Law (USL)

### 公式與參數

```text
C(N) = N / (1 + σ(N-1) + κN(N-1))

σ (sigma): 競用/序列化係數
κ (kappa): 相干/串音係數
```

### 參數的物理意義

**σ (競用)**:
- 代表爭用共享資源的排隊
- 類似 Amdahl 的串行部分
- 效果：N 增加時線性退化
- 範例：mutex 等待、資料庫鎖

**κ (相干)**:
- 代表成對通訊開銷
- 每個節點需與其他節點通訊以維持一致性
- 效果：二次方退化（N×(N-1) 對）
- 範例：cache coherence 流量、分散式共識

### 三種 Scaling 行為

| 條件 | 行為 | 曲線形狀 |
|------|------|----------|
| σ=0, κ=0 | 線性 | 直線對角 |
| σ>0, κ=0 | Amdahl | 趨近水平漸近線 |
| σ>0, κ>0 | USL | 達峰後下降（逆行） |

### 最佳並行度

C(N) 的峰值出現在：

```text
N* = sqrt((1 - σ) / κ)
```

超過 N* 後，增加處理器反而**降低**效能。

### Python 擬合範例

```python
import numpy as np
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt

def usl_model(n, sigma, kappa):
    """Universal Scalability Law 模型。"""
    return n / (1 + sigma * (n - 1) + kappa * n * (n - 1))

# 測量數據
n_data = np.array([1, 2, 4, 8, 16, 32, 64])
throughput_data = np.array([100, 185, 340, 580, 820, 900, 750])

# 標準化為相對容量
relative_capacity = throughput_data / throughput_data[0]

# 擬合 USL 參數
params, covariance = curve_fit(usl_model, n_data, relative_capacity,
                                p0=[0.01, 0.001], bounds=(0, 1))
sigma, kappa = params

print(f"競用係數 (σ): {sigma:.4f}")
print(f"相干係數 (κ): {kappa:.6f}")

# 最佳並行度
n_optimal = np.sqrt((1 - sigma) / kappa)
print(f"最佳並行度 N*: {n_optimal:.1f}")
```

### 案例研究：資料庫連線池

```text
觀察數據：
- 10 連線: 1000 TPS
- 20 連線: 1800 TPS
- 40 連線: 2800 TPS
- 80 連線: 3200 TPS (峰值!)
- 160 連線: 2400 TPS (逆行)

擬合: σ=0.02, κ=0.0001
N* = sqrt(0.98/0.0001) ≈ 99 連線

診斷: κ > 0 表示相干問題
- 連線池管理開銷
- 分散式鎖競爭
- Context switch 成本
```

---

## Roofline Model：Cache-Aware 擴展

### Cache-Aware Roofline Model (CARM)

傳統 Roofline 僅考慮 DRAM 頻寬。CARM 擴展到多層記憶體階層。

### 多重 Roofline

```text
效能 (GFLOPS)
    ^
    |  運算峰值 ─────────────────────────
    |  /  /  /  /  /
    | / L1 Roofline（最高斜率）
    |/  / L2 Roofline
    |  /  / L3 Roofline
    | /  /  / DRAM Roofline（最低斜率）
    |/  /  /  /
    └──────────────────────────────────────> 算術密度
```

### 各層 AI 計算

| 層級 | 算術密度 | 使用時機 |
|------|----------|----------|
| AI_L1 | FLOPs / L1_流量 | 數據放入 L1 |
| AI_L2 | FLOPs / L2_流量 | 數據放入 L2 |
| AI_L3 | FLOPs / L3_流量 | 數據放入 L3 |
| AI_DRAM | FLOPs / DRAM_流量 | 從記憶體 streaming |

### 使用 perf 測量

```bash
# 測量浮點運算
perf stat -e fp_arith_inst_retired.scalar_double,\
fp_arith_inst_retired.128b_packed_double ./my_program

# 測量記憶體流量（cache miss × cache line 大小）
perf stat -e L1-dcache-load-misses,L1-dcache-store-misses,\
LLC-load-misses,LLC-store-misses ./my_program
```

### 按位置優化策略

| 點位置 | 診斷 | 優化 |
|--------|------|------|
| DRAM 斜線下方 | DRAM 頻寬受限 | Prefetching, streaming store |
| L3 與 DRAM 之間 | L3 miss 問題 | 改善 data locality, blocking |
| 接近 L1 斜線，低於運算 | 低算術密度 | Loop fusion, 向量化 |
| 接近運算天花板 | 運算受限 | 更好的演算法, SIMD |

### 整數 Roofline

非浮點工作負載（編譯器、資料庫、加密）：

- Y 軸：GOPS (Giga-Operations Per Second)
- 整數運算通常比浮點快
- 對 cache latency 比浮點更敏感

### 能源 Roofline（綠色計算）

- Y 軸：GFLOPS/Watt
- 找出能源效率最佳的操作點
- 對 HPC 和資料中心很重要

---

## 排隊理論基礎

### Kendall 記號：A/S/c/K/N/D

| 符號 | 意義 | 常見值 |
|------|------|--------|
| A | 到達分佈 | M (Poisson), D (確定性), G (一般) |
| S | 服務分佈 | M (指數), D, G |
| c | 伺服器數 | 1, c, ∞ |
| K | 系統容量 | ∞ (無界), 有限 |
| N | 族群大小 | ∞, 有限 |
| D | 排隊規則 | FIFO, LIFO, Priority |

### M/M/1 模型：完整分析

**假設**:
- Poisson 到達（率 λ）
- 指數服務時間（率 μ）
- 單一伺服器
- FIFO 排隊
- 無限容量

**關鍵公式**:

```text
利用率: ρ = λ/μ（必須 < 1 才穩定）

系統內有 n 個項目的機率: P_n = (1-ρ) × ρ^n

系統內平均項目數: L = ρ/(1-ρ)

隊列內平均項目數: L_q = ρ²/(1-ρ)

系統內平均時間: W = 1/(μ-λ)

隊列內平均時間: W_q = ρ/(μ-λ)
```

**曲棍球桿效應**:

| 利用率 (ρ) | 平均隊列長度 (L) | 等待時間倍率 |
|------------|------------------|--------------|
| 50% | 1.0 | 2× 服務時間 |
| 70% | 2.3 | 3.3× |
| 80% | 4.0 | 5× |
| 90% | 9.0 | 10× |
| 95% | 19.0 | 20× |
| 99% | 99.0 | 100× |

### M/M/c 模型：多伺服器

**Erlang C 公式**（等待機率）：

```python
import math

def erlang_c(c, rho):
    """計算 M/M/c 系統中排隊的機率。"""
    a = c * rho  # 提供負載

    # Erlang C 公式
    sum_term = sum((a**k) / math.factorial(k) for k in range(c))
    last_term = (a**c) / (math.factorial(c) * (1 - rho))

    return last_term / (sum_term + last_term)

# 範例：10 個伺服器，80% 平均利用率
prob_wait = erlang_c(10, 0.8)
print(f"排隊機率: {prob_wait:.1%}")
```

### 容量規劃準則

1. **70% 準則**：延遲敏感系統，保持利用率 ≤ 70%
2. **目標等待機率**：SLA 要求下，目標 < 5% 等待機率
3. **爆發預留**：為流量突增留 30% 餘裕

### 連線池大小公式

```python
def optimal_pool_size(arrival_rate, service_time, target_wait_prob=0.05):
    """計算最佳連線池大小。"""
    rho = arrival_rate * service_time

    # 二分搜尋找到最小 c 使得 P(wait) < target
    for c in range(1, 1000):
        if c * rho > c:  # 不穩定
            continue
        if erlang_c(c, rho/c) < target_wait_prob:
            return c
    return None

# 範例：100 requests/sec, 50ms 平均服務時間
pool_size = optimal_pool_size(100, 0.05)
print(f"建議連線池大小: {pool_size} 連線")
```

---

## 工具與測量

### Performance Counter 事件

| 工具 | 最適合 | 關鍵事件 |
|------|--------|----------|
| perf | Linux, 通用 | cycles, instructions, cache-misses |
| Intel VTune | Intel CPU | 向量化, 記憶體頻寬 |
| Intel Advisor | Roofline 分析 | FLOPS, 記憶體流量 |
| Likwid | HPC, 多架構 | 可配置群組 |
| PAPI | 跨平台 | 可攜 API |

### 測量最佳實踐

1. **預熱**：測量前先執行數次迭代
2. **穩態**：確保系統達到平衡
3. **多次執行**：報告平均值與標準差
4. **控制變數**：綁定 CPU 核心、關閉頻率調整
5. **代表性負載**：使用真實工作負載

---

## 參考文獻

1. Amdahl, G.M. (1967). "Validity of the single processor approach"
2. Gustafson, J.L. (1988). "Reevaluating Amdahl's Law"
3. Gunther, N.J. (1993). "Practical Performance Analyst"
4. Williams, S. et al. (2009). "Roofline: An Insightful Visual Performance Model"
5. Little, J.D.C. (1961). "A Proof for the Queuing Formula: L = λW"
6. Kleinrock, L. (1975). "Queueing Systems, Volume 1: Theory"
7. Iyer, L.M. et al. (2015). "Cache-Aware Roofline Model"
