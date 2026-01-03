# 第二十五章：HPC Benchmarks

**Part VII: AI/HPC 篇**

---

> "The TOP500 list is not about who has the biggest computer, but about who can solve the biggest problems."
> — Jack Dongarra

## 當你的超級電腦排名第一卻跑不動你的程式

張教授的研究小組剛獲得國家實驗室最新超級電腦的使用權——在 TOP500 榜單上排名前 20。令人興奮的時刻。他們的氣候模擬程式碼在前一個系統上需要 48 小時，在這台新機器上應該會飛快。

結果並沒有。模擬花了 52 小時。比以前*還慢*。

「這怎麼可能？」張教授問系統管理員。「這台機器的 LINPACK 分數是我們舊系統的 10 倍。」

管理員同情地點點頭。「LINPACK 測量的是密集線性代數。你的程式碼是 sparse matrix 為主，有不規則的記憶體存取模式。這個新系統的計算能力很強，但每個 core 的記憶體頻寬實際上下降了。你的程式碼是 memory-bound，不是 compute-bound。」

張教授剛學到了 HPC benchmarking 的基本教訓之一：**用來排名超級電腦的 benchmark 幾乎無法告訴你這些超級電腦在你特定 workload 上會表現如何。**

這一章探討用於評估 HPC 系統的 benchmark，它們的優點、限制，以及如何為實際應用解讀它們。

---

## HPC 效能評估簡史

從 1993 年開始，**TOP500** 榜單每年發布兩次，排名全球最強大的超級電腦。它已成為「誰有最大電腦」的權威衡量標準——也是一個關於 benchmark 能與不能告訴你什麼的警世故事。

效能成長是驚人的：

| 年份 | 里程碑 | FLOPS |
|-----|--------|-------|
| 1993 | 第一份 TOP500 榜單 | 59.7 GFLOPS (CM-5, Los Alamos) |
| 1997 | 首次突破 teraFLOPS | 1.0 TFLOPS (ASCI Red, Intel) |
| 2008 | 首次突破 petaFLOPS | 1.0 PFLOPS (Roadrunner, IBM) |
| 2022 | 首次突破 exaFLOPS | 1.1 EFLOPS (Frontier, AMD) |

30 年間，peak 效能成長了約 **2000 萬倍**。但這是如何測量的，它實際上意味著什麼？

## LINPACK (HPL)

**LINPACK** 是 TOP500 排名的基礎 benchmark，測量解線性方程組的效能。

### 數學背景

LINPACK 解決的問題：

```text
Ax = b

其中：
  A: n×n 密集矩陣
  x: 未知向量
  b: 已知向量

使用 LU 分解：
  A = LU
  Ly = b  (前向替換)
  Ux = y  (後向替換)
```

### 為什麼選擇 LINPACK？

```text
優點：
1. 數學上定義明確
2. 可擴展到任意大小
3. 計算密集（FLOPS 為主）
4. 有標準的正確性驗證

缺點：
1. 不代表真實應用
2. 過度強調 FLOPS
3. 可以被針對性優化
4. 忽略記憶體和通訊
```

### HPL (High Performance LINPACK)

HPL 是 LINPACK 的平行版本，用於分散式系統：

```text
HPL 參數：
  N:  問題大小（矩陣維度）
  NB: 區塊大小
  P×Q: 處理器網格

效能計算：
  FLOPS = (2/3 × N³ + 2 × N²) / Time
```

### 執行 HPL

```bash
# 典型的 HPL 配置檔 (HPL.dat)
HPLinpack benchmark input file
Innovative Computing Laboratory, University of Tennessee
HPL.out      output file name (if any)
6            device out (6=stdout,7=stderr,file)
1            # of problems sizes (N)
100000       Ns
1            # of NBs
256          NBs
0            PMAP process mapping (0=Row-,1=Column-major)
1            # of process grids (P x Q)
8            Ps
8            Qs
16.0         threshold
1            # of panel fact
2            PFACTs (0=left, 1=Crout, 2=Right)
1            # of recursive stopping criterium
4            NBMINs (>= 1)
1            # of panels in recursion
2            NDIVs
1            # of recursive panel fact.
1            RFACTs (0=left, 1=Crout, 2=Right)
1            # of broadcast
1            BCASTs (0=1rg,1=1rM,2=2rg,3=2rM,4=Lng,5=LnM)
1            # of lookahead depth
1            DEPTHs (>=0)
2            SWAP (0=bin-exch,1=long,2=mix)
64           swapping threshold
0            L1 in (0=transposed,1=no-transposed) form
0            U  in (0=transposed,1=no-transposed) form
1            Equilibration (0=no,1=yes)
8            memory alignment in double (> 0)
```

### 結果解讀

```text
典型 HPL 輸出：

================================================================================
T/V                N    NB     P     Q               Time                 Gflops
--------------------------------------------------------------------------------
WR11C2R4      100000   256     8     8            1234.56              5.40e+05
--------------------------------------------------------------------------------

解讀：
  N = 100000 (矩陣大小)
  P×Q = 64 個處理器
  Time = 1234.56 秒
  Gflops = 540,000 GFLOPS = 540 TFLOPS
```

### 效率計算

```text
HPL 效率 = 達成 FLOPS / 理論峰值 FLOPS

典型效率：
  優化良好的系統: 70-85%
  一般系統:       50-70%
  未優化:         30-50%

影響效率的因素：
  - 問題大小（越大越好）
  - 網路頻寬和延遲
  - 記憶體頻寬
  - 軟體優化程度
```

## HPCG

**HPCG**（High Performance Conjugate Gradients）是為了補充 LINPACK 的不足而設計的 benchmark。

### 設計動機

```text
LINPACK 的問題：
  - 計算密集，記憶體存取規律
  - 現代應用往往是記憶體密集
  - LINPACK 效率高不代表應用效率高

HPCG 的目標：
  - 更接近真實應用的存取模式
  - 測量記憶體系統效能
  - 反映稀疏矩陣運算
```

### 數學背景

HPCG 使用共軛梯度法解稀疏線性系統：

```text
Ax = b

其中 A 是稀疏矩陣（來自 3D 27-point stencil）

主要運算：
1. SpMV (Sparse Matrix-Vector multiply)
2. Vector operations (AXPY, dot product)
3. Multigrid preconditioning
```

### LINPACK vs HPCG

```text
特性比較：

特性          LINPACK         HPCG
─────────────────────────────────────────
矩陣類型      密集            稀疏
存取模式      規律            不規律
瓶頸          計算            記憶體
典型效率      70-85%          1-5%
代表性        科學計算核心    真實應用
```

### 典型結果

```text
Frontier (2024):
  HPL:  1.194 EFLOPS
  HPCG: 14.05 PFLOPS

效率比較：
  HPL 效率:  ~80%
  HPCG 效率: ~1%

這個巨大差距說明：
  - 真實應用受記憶體限制
  - 純 FLOPS 不代表實際效能
```

## Graph500

**Graph500** 測量圖形分析的效能，反映資料密集型應用。

### 為什麼需要 Graph500

```text
許多重要應用是圖形導向的：
  - 社交網路分析
  - 網頁排名
  - 生物資訊學
  - 網路安全

這些應用的特點：
  - 不規則的資料存取
  - 低計算密度
  - 高記憶體頻寬需求
```

### Benchmark 內容

```text
Graph500 包含三個 kernel：

1. Graph Construction
   - 從邊列表建立圖形資料結構
   - 測量資料處理能力

2. BFS (Breadth-First Search)
   - 從隨機起點進行廣度優先搜尋
   - 主要的效能指標

3. SSSP (Single-Source Shortest Path)
   - 計算最短路徑
   - 更複雜的圖形演算法
```

### 效能指標：GTEPS

```text
GTEPS = Giga Traversed Edges Per Second
      = 每秒遍歷的邊數（十億）

計算方式：
  GTEPS = Total_Edges / Time / 10^9

典型數值：
  Top 系統:     10,000+ GTEPS
  一般 HPC:     100-1000 GTEPS
  單節點:       1-10 GTEPS
```

### 圖形規模

```text
Graph500 使用 Scale 參數定義圖形大小：

Scale    頂點數        邊數（約）
─────────────────────────────────
20       1M            16M
26       64M           1B
30       1B            16B
36       64B           1T

Scale 每增加 1，頂點數翻倍
```

### 與 LINPACK 的對比

```text
特性          LINPACK         Graph500
─────────────────────────────────────────────
資料結構      密集矩陣        稀疏圖形
存取模式      規律            隨機
計算密度      高              極低
瓶頸          計算            記憶體延遲
指標          FLOPS           GTEPS
```

## 其他 HPC Benchmarks

### STREAM

測量記憶體頻寬的經典 benchmark：

```text
四個 kernel：

Copy:   a[i] = b[i]
Scale:  a[i] = q * b[i]
Add:    a[i] = b[i] + c[i]
Triad:  a[i] = b[i] + q * c[i]

結果單位：GB/s 或 MB/s
```

```c
// STREAM Triad 核心程式碼
#pragma omp parallel for
for (int i = 0; i < N; i++) {
    a[i] = b[i] + scalar * c[i];
}
```

### NAS Parallel Benchmarks (NPB)

NASA 開發的平行計算 benchmark 套件：

```text
Benchmark    描述                    特性
─────────────────────────────────────────────────────
EP           Embarrassingly Parallel  無通訊
MG           Multigrid               長短距離通訊
CG           Conjugate Gradient      不規則存取
FT           FFT                     All-to-all 通訊
IS           Integer Sort            隨機存取
LU           LU 分解                 規律通訊
SP           Scalar Pentadiagonal    規律通訊
BT           Block Tridiagonal       規律通訊
```

### SPEC HPC

SPEC 組織的 HPC benchmark：

```text
SPEC MPI2007:
  - 真實應用的代表
  - 包含多個科學計算程式
  - 測量整體系統效能

SPEC OMP2012:
  - OpenMP 平行程式
  - 共享記憶體系統
  - 多核心效能
```

### OSU Micro-Benchmarks

測量 MPI 通訊效能：

```text
測量項目：
  - Point-to-point latency
  - Point-to-point bandwidth
  - Collective operations (AllReduce, Broadcast, etc.)
  - One-sided operations

典型結果：
  InfiniBand HDR:
    Latency: ~1 μs
    Bandwidth: ~200 Gb/s

  Ethernet 100G:
    Latency: ~5 μs
    Bandwidth: ~100 Gb/s
```

## 執行 HPC Benchmarks

### HPL 實務

```bash
# 1. 下載 HPL
wget https://www.netlib.org/benchmark/hpl/hpl-2.3.tar.gz
tar xzf hpl-2.3.tar.gz
cd hpl-2.3

# 2. 配置 Make 檔案
cp setup/Make.Linux_Intel64 Make.Linux

# 3. 編輯 Make.Linux，設定：
#    - MPI 路徑
#    - BLAS 庫（建議 Intel MKL 或 OpenBLAS）
#    - 編譯器選項

# 4. 編譯
make arch=Linux

# 5. 執行
cd bin/Linux
mpirun -np 64 ./xhpl
```

### HPCG 實務

```bash
# 1. 下載 HPCG
git clone https://github.com/hpcg-benchmark/hpcg.git
cd hpcg

# 2. 配置
mkdir build && cd build
../configure Linux_MPI

# 3. 編譯
make

# 4. 準備輸入檔 (hpcg.dat)
cat > hpcg.dat << EOF
HPCG benchmark input file
Sandia National Laboratories; University of Tennessee, Knoxville
104 104 104
60
EOF

# 5. 執行
mpirun -np 64 ./xhpcg
```

### Graph500 實務

```bash
# 1. 下載
git clone https://github.com/graph500/graph500.git
cd graph500/src

# 2. 編譯
make

# 3. 執行 (Scale 20, 16 edges per vertex)
mpirun -np 16 ./graph500_mpi_simple 20 16
```

## 結果分析與報告

### TOP500 提交格式

```text
提交 TOP500 需要：

1. 系統資訊
   - 處理器型號和數量
   - 記憶體容量
   - 互連網路
   - 作業系統

2. HPL 結果
   - Rmax: 達成的最高效能
   - Rpeak: 理論峰值
   - N: 問題大小
   - 效率: Rmax/Rpeak

3. 功耗（可選，用於 GREEN500）
   - 測量方法
   - 功耗數值
```

### 效能分析

```text
分析 HPC benchmark 結果時考慮：

1. 效率
   達成效能 / 理論峰值

2. 擴展性
   效能隨節點數的變化

3. 瓶頸識別
   - HPL 效率高但 HPCG 低 → 記憶體瓶頸
   - Graph500 低 → 記憶體延遲問題
   - OSU 延遲高 → 網路問題

4. 能效
   GFLOPS/W 或 GTEPS/W
```

### 常見問題

```text
1. HPL 效率低
   - 問題大小不夠大
   - 區塊大小不適合
   - 網路成為瓶頸
   - BLAS 庫未優化

2. HPCG 效率極低
   - 這是正常的（通常 1-5%）
   - 反映記憶體系統限制
   - 可以嘗試優化記憶體配置

3. Graph500 效能差
   - 記憶體延遲是關鍵
   - NUMA 配置很重要
   - 考慮使用 huge pages
```

## HPC Benchmarks 的未來

### 新興 Benchmarks

```text
1. HPL-MxP (Mixed Precision)
   - 使用混合精度
   - 反映 AI 硬體的能力
   - 2024 年開始追蹤

2. MLPerf HPC
   - AI 在 HPC 上的應用
   - 科學計算 + 機器學習

3. IO500
   - 儲存系統效能
   - 對資料密集應用重要
```

### 趨勢

```text
1. 從 FLOPS 到多維指標
   - 效能不只是計算速度
   - 記憶體、通訊、能效都重要

2. 應用導向
   - 真實應用比合成 benchmark 更有意義
   - Mini-apps 成為趨勢

3. 能效優先
   - GREEN500 重要性增加
   - 功耗成為設計限制
```

## 張教授故事的結局

六個月後，張教授的研究小組完成了他們的分析。那台「較慢」的新超級電腦其實並沒有慢——只是需要不同的優化。

舊系統每個 core 有很高的記憶體頻寬，這與他們原來的程式碼相匹配。新系統每個 core 有更多計算能力但較少頻寬，這要求他們重新結構演算法以提高 arithmetic intensity。

優化後，新系統只用 12 小時而不是 48 小時就完成了氣候模擬——4 倍的改進。但他們必須通過數月的演算法工作來贏得這個改進。

「LINPACK 什麼都沒告訴我們，」張教授在系上會議上說。「新機器的 LINPACK 分數是 10 倍，但我們經過重大努力後只得到 4 倍加速。使用不同程式碼的人可能得到 8 倍。使用更加 memory-bound 的程式碼的人可能只得到 0.5 倍。」

「那 LINPACK 有什麼意義？」一個學生問。

「它是一個共同的標尺，」張教授回答。「它告訴你系統的一些事情，但不是全部。真正的教訓是**沒有單一的 benchmark 能捕捉效能的所有面向。TOP500 排名超級電腦，但它不排名它們運行你的程式碼會有多好。**」

---

## Summary

HPC Benchmarks 提供了評估超級電腦效能的標準方法：

### 主要 Benchmarks

- **HPL/LINPACK**: 密集線性代數，TOP500 基礎
- **HPCG**: 稀疏運算，更接近真實應用
- **Graph500**: 圖形分析，資料密集型
- **STREAM**: 記憶體頻寬

### 關鍵洞察

- HPL 效率高不代表應用效率高
- HPCG 效率通常只有 1-5%
- 不同 benchmark 測量不同面向

### 實務建議

- 使用多個 benchmark 評估系統
- 關注效率而非絕對效能
- 考慮能效（GREEN500）
- 結合應用 benchmark 進行評估
