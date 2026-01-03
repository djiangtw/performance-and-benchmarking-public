# 第五章：CPU Benchmarks

**Part II: 工具篇**

---

> "Benchmarks are like statistics: you can prove anything with them if you try hard enough."
> — Unknown

## Dhrystone 的啟示

1984 年，Reinhold Weicker 發布了 Dhrystone benchmark。這是一個短小的 C 程式，用來測量 CPU 的整數運算效能。三十多年後的今天，它仍然被廣泛使用。

但 Dhrystone 有一個根本性的問題，讓我從一個故事開始。

幾年前，我在評估兩款嵌入式處理器。廠商 A 宣稱他們的晶片有 3.0 DMIPS/MHz，廠商 B 說他們有 2.8 DMIPS/MHz。看起來 A 比較快，對吧？

我們買了兩塊開發板，跑了 Dhrystone。結果：

```text
Chip A: 3.1 DMIPS/MHz (與規格相符)
Chip B: 2.9 DMIPS/MHz (與規格相符)
```

很好，規格是準確的。然後我們跑了實際的應用程式 — 一個影像處理 pipeline。結果：

```text
Chip A: 45 fps
Chip B: 62 fps
```

等等，Chip B 竟然快了 38%？不是說 A 的 DMIPS 比較高嗎？

這就是 Dhrystone 的問題。

## Dhrystone 為什麼不可靠

### 問題 1: 太小，容易放進 cache

整個 Dhrystone 程式只有幾 KB。在現代處理器上，它完全可以放進 L1 instruction cache。這意味著它測量的是「最佳情況」，而不是真實世界的效能。

```text
Dhrystone code size: ~4 KB
L1 I-cache size:     32-64 KB

結果: 100% cache hit rate（不現實）
```

### 問題 2: 編譯器可以「作弊」

Dhrystone 的原始碼有一些可以被優化掉的計算。聰明的編譯器可以大幅提升分數。

```c
// Dhrystone 中的一段程式碼
Proc_1(Ptr_Val_Par)
{
    // 這個函數的結果可能沒被使用
    // 編譯器可能會把整個函數優化掉
}
```

這就是為什麼 DMIPS 數字有時候會標註編譯器版本：

```text
「3.0 DMIPS/MHz (GCC 4.8, -O2)」
「4.2 DMIPS/MHz (Commercial Compiler X, -O3)」
```

同一顆晶片，不同編譯器，分數差 40%。這測的是 CPU 還是編譯器？

### 問題 3: 不代表真實 workload

Dhrystone 是 1984 年設計的，基於當時「典型」程式的指令分布。但現代程式完全不同：

- 更多的 memory access
- 更複雜的 control flow
- 更大的 working set
- 更多的 SIMD 和浮點運算

用 Dhrystone 來預測現代應用程式的效能，就像用 1984 年的交通數據來預測今天的塞車情況。

## CoreMark：現代替代品

EEMBC（Embedded Microprocessor Benchmark Consortium）在 2009 年發布了 CoreMark，作為 Dhrystone 的替代品。

### CoreMark 的改進

**1. 禁止編譯器作弊**

CoreMark 的結果會被驗證。如果編譯器優化掉了計算，驗證會失敗。

```c
// CoreMark 用 CRC 驗證結果
crc = crc_calc(result);
if (crc != EXPECTED_CRC) {
    // 編譯器作弊了，結果無效
}
```

**2. 更大的 code footprint**

CoreMark 大約 16-32 KB，比 Dhrystone 大，但仍然可能放進 L1 cache。

**3. 更現代的 workload mix**

包含了 list processing、matrix operations、state machine 等更接近現代應用的操作。

### CoreMark 的限制

CoreMark 比 Dhrystone 好，但仍然有限制：

1. **仍然是 synthetic benchmark** — 不是真實應用
2. **仍然偏小** — 主要測量 cache-hot 效能
3. **單一分數** — 無法區分不同類型的 workload

## SPEC CPU：業界黃金標準

如果你需要嚴肅的 CPU 效能評估，SPEC CPU 是業界標準。

### SPEC CPU 是什麼

SPEC（Standard Performance Evaluation Corporation）維護一系列 benchmark suites。SPEC CPU 包含：

- **SPECint**: 整數運算（編譯器、壓縮、資料庫引擎等）
- **SPECfp**: 浮點運算（科學計算、模擬等）

每個 suite 包含十幾個真實的應用程式，不是 synthetic code。

### SPEC CPU 2006 vs 2017

目前有兩個主要版本在使用：

| 版本 | 發布年份 | 狀態 | 適用場景 |
| ---- | -------- | ---- | -------- |
| SPEC CPU 2006 | 2006 | 仍廣泛使用 | 學術研究、歷史比較 |
| SPEC CPU 2017 | 2017 | 最新版本 | 產業評估、新系統 |

### SPEC CPU 2006 的組成

```text
SPECint 2006 (Integer)
----------------------
400.perlbench      Perl interpreter
401.bzip2          Compression
403.gcc            C compiler
429.mcf            Combinatorial optimization
445.gobmk          AI: Go game
456.hmmer          Search gene sequence
458.sjeng          AI: Chess
462.libquantum     Quantum computing simulation
464.h264ref        Video compression
471.omnetpp        Network simulation
473.astar          Path-finding
483.xalancbmk      XML processing

SPECfp 2006 (Floating Point)
----------------------------
410.bwaves         Fluid dynamics
416.gamess         Quantum chemistry
433.milc           Physics: QCD
434.zeusmp         Physics: CFD
... (and more)
```

SPEC 2006 仍然被學術界廣泛使用，因為：

- 大量已發表的論文使用 2006 作為基準
- 歷史數據豐富，易於比較
- 某些 benchmark（如 `mcf`、`gcc`）是經典的 memory-bound 和 compute-bound 代表

### SPEC CPU 2017 的組成

```text
SPECint 2017 Rate (Integer)
----------------------------
500.perlbench_r    Perl interpreter
502.gcc_r          C compiler
505.mcf_r          Route planning
520.omnetpp_r      Network simulation
523.xalancbmk_r    XML processing
525.x264_r         Video compression
531.deepsjeng_r    AI game playing
541.leela_r        Monte Carlo Go
548.exchange2_r    AI puzzle solving
557.xz_r           Data compression

SPECfp 2017 Rate (Floating Point)
---------------------------------
503.bwaves_r       Fluid dynamics
507.cactuBSSN_r    Physics
508.namd_r         Molecular dynamics
510.parest_r       Biomedical imaging
511.povray_r       Ray tracing
... (and more)
```

2017 版本的改進：

- 更大的 working set（反映現代應用）
- 更多 multi-threaded workload（rate 和 speed 版本）
- 移除了一些過時的 benchmark
- 加入 AI/ML 相關的 workload（如 `leela`）

### 為什麼 SPEC 比較可信

**1. 真實應用程式**

這些不是為了 benchmark 而寫的 synthetic code。它們是真正被使用的軟體。

**2. 嚴格的執行規則**

- 必須跑完整的 workload（不能 cherry-pick）
- 必須報告完整的環境設定
- 結果要經過 SPEC 審核才能發布

**3. 多個 workload 的組合分數**

單一 workload 可以被針對性優化。但要同時優化十幾個不同的應用程式，需要真正的架構改進。

### SPEC 的缺點

1. **昂貴** — 商業授權費用不菲
2. **耗時** — 跑完整個 suite 可能需要幾天
3. **複雜** — 需要專業知識來正確設定和解讀

對於嵌入式系統和日常比較，SPEC 可能是 overkill。

## Whetstone：浮點運算的老前輩

Whetstone 是 1972 年發布的浮點 benchmark，比 Dhrystone 還老。它測量 MWIPS（Millions of Whetstone Instructions Per Second）。

### 為什麼還有人用

1. **歷史資料** — 幾十年的數據可以比較
2. **簡單** — 幾分鐘就能跑完
3. **浮點專注** — 如果你只關心浮點效能

### 為什麼不應該用

和 Dhrystone 一樣的問題：太舊、太小、太容易被優化。

現代的替代品是 LINPACK（用於 HPC 排名）或 SPEC FP。

## 如何正確使用 CPU Benchmarks

### 規則 1: 知道你在測什麼

每個 benchmark 測量不同的東西：

| Benchmark | 主要測量 | 適用場景 |
| --------- | -------- | -------- |
| Dhrystone | 整數運算（小程式） | 快速比較，嵌入式 |
| CoreMark | 整數運算（較現代） | 嵌入式，MCU |
| SPEC CPU | 真實應用效能 | 伺服器，桌面 |
| Whetstone | 浮點運算（老舊） | 歷史比較 |
| LINPACK | 線性代數 | HPC |

### 規則 2: 不要只看單一數字

```text
Bad:  「Chip A: 5000 CoreMark」

Good: 「Chip A: 5000 CoreMark @ 1GHz
       - CPU: ARM Cortex-A72, 32KB L1-I, 32KB L1-D, 1MB L2
       - Compiler: GCC 11.2 -O3 -mcpu=cortex-a72
       - CoreMark/MHz: 5.0」
```

單一數字隱藏了太多資訊。報告時應該包含硬體規格、編譯器版本和 flags。

### 規則 3: 比較時確保條件相同

```text
Bad:  「Chip A (3.0 GHz): 15000 CoreMark
       Chip B (2.5 GHz): 12000 CoreMark
       結論：A 比較快」

Good: 「Chip A: 5000 CoreMark/GHz
       Chip B: 4800 CoreMark/GHz
       結論：在相同頻率下 A 快 4%」
```

Normalize 到每 MHz 或每瓦特，才能公平比較。

### 規則 4: 用多個 benchmark 交叉驗證

回到我開頭的故事 — Chip A 有更高的 DMIPS，但 Chip B 在實際應用上更快。

如果我們當時多跑幾個 benchmark：

```text
Chip A:
  Dhrystone: 3.1 DMIPS/MHz
  CoreMark:  3.2 CM/MHz
  Memory BW: 1.5 GB/s

Chip B:
  Dhrystone: 2.9 DMIPS/MHz
  CoreMark:  3.0 CM/MHz
  Memory BW: 3.2 GB/s      ← 這裡差很多！
```

原來 Chip B 的 memory bandwidth 是 A 的兩倍。我們的影像處理 pipeline 是 memory-bound 的，所以 B 更快。

**單一 benchmark 永遠不夠。**

### 規則 5: 跨架構比較要謹慎

不同 CPU 架構的 Dhrystone/CoreMark 分數不能直接比較：

```text
典型 DMIPS/MHz 參考值（編譯器和優化不同會有差異）
──────────────────────────────────────────────────────
Architecture          DMIPS/MHz    CoreMark/MHz
──────────────────────────────────────────────────────
ARM Cortex-M0+        0.95         2.4
ARM Cortex-M3         1.25         3.3
ARM Cortex-M4         1.25         3.4
ARM Cortex-M7         2.14         5.0
ARM Cortex-A53        2.3          5.5
ARM Cortex-A72        4.7          8.0
──────────────────────────────────────────────────────
RISC-V RV32IMC        1.2-1.8      2.5-3.5
SiFive E31 (RV32IMAC) 1.61         3.1
SiFive E76 (RV32IMAFC)2.36         4.5
SiFive U74 (RV64GC)   2.5          5.0
──────────────────────────────────────────────────────
x86 Skylake           ~5.0         ~8.0
x86 Zen 3             ~5.5         ~9.0
──────────────────────────────────────────────────────
```

**注意**：這些數字高度依賴編譯器版本、優化等級和 ISA 擴展。同一顆 RISC-V 核心在不同編譯器下可能差 30%。

## 跑 Benchmark 的實務建議

### 設定環境

```bash
# 1. 固定 CPU 頻率
sudo cpupower frequency-set -g performance
sudo cpupower frequency-set -f 2.0GHz

# 2. 禁用 turbo
echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost

# 3. 綁定 CPU
taskset -c 0 ./coremark

# 4. 設定優先權
sudo nice -n -20 ./coremark
```

### 記錄完整環境

```markdown
## Benchmark Environment

- **CPU**: Intel Core i7-10700 @ 2.9 GHz (locked)
- **Memory**: 32GB DDR4-3200
- **OS**: Ubuntu 22.04, kernel 5.15.0
- **Compiler**: GCC 11.2.0
- **Flags**: -O3 -march=native
- **CoreMark Version**: 1.01
- **Iterations**: 30000 (runtime ~10 seconds)
- **Date**: 2024-01-15
```

### 跑多次，報告統計

```text
CoreMark Results (10 runs):
  Mean:   24567.3 iterations/sec
  StdDev: 123.4 (0.5%)
  Min:    24312
  Max:    24789
```

## 回到那個影像處理專案

當我們發現 Chip A 的 Dhrystone 分數更高但實際效能更差時，我學到了重要的一課：

**Benchmark 是工具，不是答案。**

最後我們選擇了 Chip B，因為我們的應用是 memory-bound 的。如果我們的應用是 compute-bound 的，可能會選 Chip A。

正確的方法是：

1. 先了解你的 workload 特性（CPU-bound? Memory-bound? I/O-bound?）
2. 選擇適合的 benchmark 來評估
3. 用多個 benchmark 交叉驗證
4. 最後，在實際應用上測試

沒有任何 benchmark 可以替代實際應用的測試。

## Summary

CPU benchmarks 是評估處理器效能的工具，但每個都有其限制：

### Dhrystone

- 優點：快速、普遍、歷史數據多
- 缺點：太小、可被編譯器優化、不代表現代 workload
- 適用：嵌入式系統的快速比較

### CoreMark

- 優點：比 Dhrystone 現代、防作弊設計
- 缺點：仍然是 synthetic、仍然偏小
- 適用：嵌入式系統、MCU 評估

### SPEC CPU

- 優點：真實應用、嚴格規則、業界標準
- 缺點：昂貴、耗時、複雜
- 適用：伺服器、桌面系統的正式評估

### 正確使用方式

- 知道每個 benchmark 測量什麼
- 不要只看單一數字
- 確保比較條件相同
- 用多個 benchmark 交叉驗證
- 最終在實際應用上測試
