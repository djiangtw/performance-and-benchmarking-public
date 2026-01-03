# 第八章：Profiling Tools

**Part II: 工具篇**

---

> "Premature optimization is the root of all evil."
> — Donald Knuth
>
> "But you can't optimize what you don't measure."
> — Also Donald Knuth (paraphrased)

## 那個優化錯地方的三週

我曾經花了三週優化一個函數。

那是一個影像處理的 pipeline，執行時間太長。我看了程式碼，覺得瓶頸一定在 pixel processing 的迴圈——畢竟那裡有百萬次迭代。

於是我開始優化：SIMD 向量化、loop unrolling、cache blocking...三週後，那個迴圈快了 5 倍。

整體效能提升？3%。

因為真正的瓶頸不在那裡。是 I/O。是讀取檔案的時間。那個我完全沒看的部分。

如果當時我先跑 profiler，五分鐘就能發現真正的瓶頸。三週的工作，本可以用五分鐘避免。

這就是 profiling 的價值。

## Profiling 的基本概念

### Sampling vs Instrumentation

Profiler 有兩種主要方法：

**Sampling（採樣）**

```text
每隔 N 毫秒，暫停程式，記錄當前執行位置
     ↓
統計哪些函數出現最多次
     ↓
出現越多 = 執行時間越長
```

優點：低 overhead，不影響程式行為
缺點：統計近似，可能錯過短函數

**Instrumentation（插樁）**

```text
在每個函數入口/出口插入計時程式碼
     ↓
精確記錄每次呼叫的時間
     ↓
完全精確的 call count 和時間
```

優點：精確
缺點：高 overhead，可能改變程式行為

### 常見的 Profiler

| 工具 | 類型 | 平台 | 特點 |
|------|------|------|------|
| perf | Sampling | Linux | 最強大，硬體 PMU 支援 |
| gprof | Instrumentation | Unix | 經典，但已過時 |
| Valgrind | Simulation | Linux/macOS | 精確但很慢 |
| VTune | Sampling | Linux/Windows | Intel 官方，GUI |
| Instruments | Sampling | macOS | Apple 官方 |

## gprof：經典的 Instrumentation Profiler

gprof 是 1980 年代 BSD Unix 的產物，至今仍被廣泛教學使用。了解它的工作原理和限制，有助於理解現代工具的優勢。

### 基本使用

```bash
# 1. 編譯時加上 -pg flag
gcc -pg -O2 -o my_program my_program.c

# 2. 執行程式（會產生 gmon.out）
./my_program

# 3. 分析結果
gprof my_program gmon.out > analysis.txt
```

### gprof 輸出解讀

```text
Flat profile:

Each sample counts as 0.01 seconds.
  %   cumulative   self              self     total
 time   seconds   seconds    calls  ms/call  ms/call  name
 45.23      1.23     1.23   100000     0.01     0.02  process_pixel
 23.45      1.87     0.64   100000     0.01     0.01  apply_filter
 12.34      2.21     0.34        1   340.00   450.00  main
  8.76      2.45     0.24  1000000     0.00     0.00  get_value
```

- **% time**: 該函數佔總時間的百分比
- **self seconds**: 函數本身（不含 callees）的時間
- **calls**: 呼叫次數
- **self ms/call**: 每次呼叫的時間

### Call Graph

gprof 也提供 call graph：

```text
                     Call graph

granularity: each sample hit covers 2 byte(s) for 0.37% of 2.72 seconds

index % time    self  children    called     name
                1.23    0.87  100000/100000      main [1]
[2]     77.2    1.23    0.87  100000         process_pixel [2]
                0.64    0.00  100000/100000      apply_filter [3]
```

這告訴你：`main` 呼叫了 `process_pixel` 100000 次。

### gprof 的嚴重限制

**1. 只能分析編譯時 instrumented 的程式碼**

```bash
# 這些不會出現在 gprof 報告中：
# - 系統呼叫時間
# - 動態連結庫（除非也用 -pg 編譯）
# - I/O 等待時間
```

**2. Instrumentation 本身會改變效能特性**

```c
// 每個函數入口都被插入計時程式碼
void my_function() {
    _mcount();  // gprof 插入的 instrumentation
    // ... 原始程式碼
}
```

這個 overhead 對小函數影響很大。

**3. 採樣解析度太低**

gprof 使用 10ms 的採樣間隔，對於執行時間短的程式不準確。

**4. 不支援多執行緒**

gprof 設計於單執行緒時代，對多執行緒程式的支援很差。

**5. 無法看到 inlined 函數**

如果編譯器 inline 了函數，gprof 看不到它。

### 什麼時候還會用 gprof

- 教學目的（概念簡單易懂）
- 老舊系統沒有 perf
- 快速 sanity check（總比什麼都沒有好）

### gprof vs perf

| 面向 | gprof | perf |
|------|-------|------|
| 機制 | Instrumentation | Sampling (PMU) |
| Overhead | 高 (10-30%) | 低 (<5%) |
| 系統呼叫 | 看不到 | 可以看到 |
| 共享庫 | 需要重編譯 | 直接支援 |
| 多執行緒 | 差 | 好 |
| 學習曲線 | 簡單 | 中等 |

**結論**：除非有特殊原因，現代 Linux 上應該優先使用 perf。

## perf：Linux 效能分析利器

perf 是 Linux kernel 內建的效能分析工具，功能極為強大。

### 基本使用

```bash
# 記錄效能資料
perf record ./my_program

# 查看報告
perf report
```

### perf stat：快速概覽

```bash
$ perf stat ./my_program

 Performance counter stats for './my_program':

          3,254.32 msec task-clock                #    0.998 CPUs utilized
               127      context-switches          #   39.024 /sec
                12      cpu-migrations            #    3.687 /sec
            45,231      page-faults               #   13.900 K/sec
    12,456,789,012      cycles                    #    3.829 GHz
     8,234,567,890      instructions              #    0.66  insn per cycle
     1,234,567,890      branches                  #  379.345 M/sec
        45,678,901      branch-misses             #    3.70% of all branches

       3.260123456 seconds time elapsed
```

這些數字告訴你：

- **insn per cycle (IPC)**: 0.66 表示效能不佳（現代 CPU 應該 2-4）
- **branch-misses**: 3.7% 可能是問題
- **page-faults**: 如果很高，可能是 memory allocation 問題

### perf record + perf report

```bash
# 記錄（-g 表示記錄 call stack）
perf record -g ./my_program

# 互動式報告
perf report
```

```text
Overhead  Command      Shared Object        Symbol
  45.23%  my_program   my_program           [.] process_pixel
  23.45%  my_program   libc.so.6            [.] memcpy
  12.34%  my_program   my_program           [.] read_file
   8.76%  my_program   libm.so.6            [.] exp
   ...
```

現在你知道 `process_pixel` 佔了 45% 的時間。這才是該優化的地方。

### 常用 perf 事件

```bash
# CPU cycles
perf stat -e cycles,instructions ./program

# Cache misses
perf stat -e L1-dcache-load-misses,L1-dcache-loads ./program

# Branch prediction
perf stat -e branch-misses,branches ./program

# 列出所有可用事件
perf list
```

### perf 進階：annotate

```bash
# 看原始碼層級的熱點
perf annotate process_pixel
```

```text
       │    void process_pixel(int* data, int n) {
       │        for (int i = 0; i < n; i++) {
 45.23 │            data[i] = expensive_calc(data[i]);
       │        }
       │    }
```

現在你知道是 `expensive_calc` 那一行最慢。

## Flame Graphs：視覺化 Call Stack

Flame Graph 是 Brendan Gregg 發明的視覺化方法，讓你一眼看出程式的熱點。

### 什麼是 Flame Graph

```text
┌─────────────────────────────────────────────────────────────┐
│                          main                                │
├─────────────────────────────┬───────────────────────────────┤
│       process_image         │          read_file            │
├─────────────┬───────────────┤                               │
│ process_row │  apply_filter │                               │
├─────────────┴───────────────┤                               │
│        process_pixel        │                               │
└─────────────────────────────┴───────────────────────────────┘

寬度 = 時間佔比
高度 = Call stack 深度
```

- **X 軸**：不是時間順序，是按字母排序的函數名稱
- **Y 軸**：Call stack 深度
- **寬度**：函數（包含其 children）佔的 CPU 時間比例

### 生成 Flame Graph

```bash
# 1. 用 perf 記錄
perf record -g ./my_program

# 2. 產生可讀的 stack trace
perf script > out.perf

# 3. 用 FlameGraph 工具轉換
git clone https://github.com/brendangregg/FlameGraph.git
./FlameGraph/stackcollapse-perf.pl out.perf > out.folded
./FlameGraph/flamegraph.pl out.folded > flamegraph.svg

# 4. 用瀏覽器打開 SVG
firefox flamegraph.svg
```

### 閱讀 Flame Graph

1. **找最寬的「平台」** — 這是花最多時間的地方
2. **從下往上看** — 下面是 caller，上面是 callee
3. **點擊可以 zoom in** — SVG 是互動式的

### 常見模式

**Pattern 1: 單一熱點**

```text
┌──────────────────────────────────────────┐
│                  main                     │
├──────────────────────────────────────────┤
│              hot_function (90%)           │
└──────────────────────────────────────────┘
```

→ 優化 `hot_function`

**Pattern 2: 寬闊的底部**

```text
┌──────────────────────────────────────────┐
│                  main                     │
├────┬────┬────┬────┬────┬────┬────┬───────┤
│ f1 │ f2 │ f3 │ f4 │ f5 │ f6 │ f7 │ ...   │
└────┴────┴────┴────┴────┴────┴────┴───────┘
```

→ 沒有單一熱點，需要整體優化或換演算法

**Pattern 3: 深而窄的 stack**

```text
┌───┐
│ a │
├───┤
│ b │
├───┤
│ c │
├───┤
│ d │ ← 實際工作在這裡
└───┘
```

→ 考慮減少 call stack 深度，或 inline

## Valgrind：記憶體和 Cache 分析

Valgrind 是一個 instrumentation framework，最常用的工具是 Memcheck（記憶體錯誤檢測）和 Cachegrind（cache 分析）。

### Cachegrind：Cache 行為分析

```bash
valgrind --tool=cachegrind ./my_program
```

```text
==12345== Cachegrind, a cache and branch-prediction profiler
==12345==
==12345== I   refs:      1,234,567,890
==12345== I1  misses:          123,456
==12345== LLi misses:           12,345
==12345== I1  miss rate:          0.01%
==12345== LLi miss rate:          0.00%
==12345==
==12345== D   refs:        456,789,012  (234,567,890 rd + 222,221,122 wr)
==12345== D1  misses:       12,345,678  (  8,765,432 rd +   3,580,246 wr)
==12345== LLd misses:        1,234,567  (    876,543 rd +     358,024 wr)
==12345== D1  miss rate:           2.7% (        3.7%   +         1.6%)
==12345== LLd miss rate:           0.3% (        0.4%   +         0.2%)
```

- **I refs**: Instruction fetches
- **D refs**: Data reads/writes
- **D1 misses**: L1 data cache misses
- **LLd misses**: Last-level cache misses（會去 DRAM）

### cg_annotate：看每行的 cache 行為

```bash
cg_annotate cachegrind.out.12345
```

```text
--------------------------------------------------------------------------------
         Ir         Dr         Dw      D1mr      D1mw
--------------------------------------------------------------------------------
  1,234,567    456,789    123,456    45,678     1,234  my_program.c:process_pixel
    234,567    123,456     45,678    12,345       456  my_program.c:apply_filter
    ...
```

### Callgrind：Call Graph 分析

```bash
valgrind --tool=callgrind ./my_program

# 視覺化
kcachegrind callgrind.out.12345
```

KCachegrind 提供互動式的 call graph 視覺化，可以看：
- 每個函數的 inclusive/exclusive 時間
- Call graph
- Source code annotation

### Valgrind 的限制

1. **非常慢** — 通常慢 10-50 倍
2. **不是真實執行** — 是在虛擬 CPU 上執行
3. **不支援 GPU** — 只能分析 CPU 程式碼

## Intel VTune：專業級分析

VTune 是 Intel 的官方 profiler，對 Intel CPU 有最好的支援。

### 安裝

```bash
# Intel oneAPI Base Toolkit 包含 VTune
# 下載：https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html

# 命令行使用
vtune -collect hotspots ./my_program

# GUI
vtune-gui
```

### 常用分析類型

| Analysis | 用途 |
|----------|------|
| Hotspots | 找出最熱的函數 |
| Microarchitecture Exploration | CPU pipeline 分析 |
| Memory Access | Memory bandwidth 和 latency |
| Threading | 多執行緒效能和 lock contention |

### Hotspots 分析

```bash
vtune -collect hotspots -result-dir r001-hotspots ./my_program
vtune -report summary -result-dir r001-hotspots
```

```text
Elapsed Time:       10.234s
CPU Time:           9.876s
    Effective Time: 8.765s
    Spin Time:      1.111s

Top Hotspots:
Function              Module          CPU Time
--------------------------------------------
process_pixel         my_program      4.567s
memcpy                libc.so.6       2.345s
apply_filter          my_program      1.234s
```

### Microarchitecture 分析

```bash
vtune -collect uarch-exploration -result-dir r002-uarch ./my_program
```

這會告訴你 CPU pipeline 的瓶頸：
- Front-end bound（instruction fetch/decode）
- Back-end bound（execution units）
- Memory bound（cache/memory）
- Bad speculation（branch misprediction）

## macOS Instruments

如果你在 macOS 上開發，Instruments 是內建的 profiler。

### 使用 Instruments

```bash
# 命令行
xcrun xctrace record --template "Time Profiler" --launch ./my_program

# 或打開 GUI
open /Applications/Xcode.app/Contents/Applications/Instruments.app
```

### 常用 Templates

| Template | 用途 |
|----------|------|
| Time Profiler | CPU 時間分析 |
| Allocations | Memory allocation 追蹤 |
| Leaks | Memory leak 檢測 |
| System Trace | 系統層級分析 |

## 實務工作流程

### Step 1: 先用 perf stat 快速看

```bash
perf stat ./my_program
```

看 IPC、cache misses、branch misses 有沒有異常。

### Step 2: 用 perf record 找熱點

```bash
perf record -g ./my_program
perf report
```

找出最熱的函數。

### Step 3: 生成 Flame Graph 視覺化

```bash
perf script | ./stackcollapse-perf.pl | ./flamegraph.pl > flame.svg
```

一眼看出整體結構。

### Step 4: 深入分析

根據問題類型選擇工具：
- Cache 問題 → Cachegrind 或 VTune Memory Access
- Branch 問題 → perf 的 branch-misses 事件
- 多執行緒問題 → VTune Threading

### Step 5: 優化後再次 profile

```bash
# Before
perf stat ./my_program_v1

# After
perf stat ./my_program_v2

# 比較
```

確認優化有效。

## 常見陷阱

### 陷阱 1: Debug build 的 overhead

```bash
# Bad: debug build
gcc -g -O0 program.c
perf record ./a.out  # 結果不代表 production

# Good: release build with debug info
gcc -g -O3 program.c
perf record ./a.out  # 更接近真實效能
```

### 陷阱 2: Compiler 優化改變行為

```c
// 原始碼
for (int i = 0; i < n; i++) {
    result += data[i];
}

// 編譯器可能 vectorize 成 SIMD
// Profile 會顯示不同的熱點
```

用 `-fno-omit-frame-pointer` 保留 frame pointer，讓 call stack 更準確。

### 陷阱 3: 短執行時間的 noise

```bash
# Bad: 太短，noise 太大
perf stat ./quick_program  # 0.01 秒

# Good: 執行夠長時間
perf stat ./quick_program --iterations=10000  # 10 秒
```

## 回到那個三週的故事

如果當時我這樣做：

```bash
$ perf record -g ./image_pipeline
$ perf report

Overhead  Symbol
  65.23%  read_file      ← 這裡才是瓶頸！
  23.45%  write_file
   8.76%  process_pixel  ← 我花三週優化的地方
   ...
```

五分鐘就能發現 I/O 才是瓶頸。三週的優化，本可以用在正確的地方。

## Summary

Profiling 是效能優化的第一步：

**工具選擇**

- perf: Linux 首選，免費強大
- Flame Graph: 視覺化 call stack
- Valgrind/Cachegrind: Cache 行為分析
- VTune: Intel CPU 深度分析
- Instruments: macOS 開發

**工作流程**

1. `perf stat` 快速概覽
2. `perf record` + `perf report` 找熱點
3. Flame Graph 視覺化
4. 深入分析（cache/branch/threading）
5. 優化後再次 profile

**核心原則**

- 先 profile，再優化
- 優化前不要猜測瓶頸
- 用 release build profile
- 確保執行時間夠長

