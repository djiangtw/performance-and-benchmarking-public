# 第四章：呈現結果

**Part I: 基礎篇**

---

> "The greatest value of a picture is when it forces us to notice what we never expected to see."
> — John Tukey

## 那張讓我們輸掉合約的圖

這是幾年前的事。我們團隊花了三個月優化一個關鍵模組，效能提升了 35%。這是個很大的進步，我們很興奮地準備向客戶展示。

我的同事 Mark 負責做簡報。他用 Excel 畫了一張 bar chart：

```text
Performance Comparison

Old System    ████████████████████████████████████████  1000 ms
New System    █████  650 ms
```

看起來很棒，對吧？新系統明顯短很多。

但是等等——這就是問題所在。

但客戶的技術總監皺著眉頭說：「等等，這張圖的 Y 軸從哪裡開始？」

Mark 說：「從 600 開始，這樣差異比較明顯。」

房間裡安靜了幾秒鐘。

「所以實際上，」技術總監說，「你們是從 1000 降到 650。如果 Y 軸從 0 開始，差異看起來只有這樣：」

```text
Performance Comparison (Y-axis from 0)

Old    ████████████████████████████████████████████████████████████████████████████████  1000 ms
New    █████████████████████████████████████████████████████████████████  650 ms
```

「35% 的改進是真的，」他說，「但你們的圖讓它看起來像是 80% 的改進。這讓我懷疑你們其他的數據是否也有類似的問題。」

我們沒有拿到那個合約。

## 誤導性圖表的常見手法

Mark 犯的錯誤很常見。以下是一些經常被（有意或無意）用來誇大結果的手法：

### 1. 截斷 Y 軸

最常見的手法。把 Y 軸從非零值開始，小差異看起來像大差異。

```text
誤導版本（Y 從 95 開始）：
A    █  95
B    ████████████  100

正確版本（Y 從 0 開始）：
A    ███████████████████████████████████████████████  95
B    ██████████████████████████████████████████████████  100
```

5% 的差異在截斷版本看起來像是 5 倍的差異。

### 2. 選擇性的數據範圍

只展示對你有利的數據點。

```text
「我們的產品在過去三個月持續領先！」
（但前六個月都是落後的，只是沒放進圖裡）
```

### 3. 雙 Y 軸的濫用

用兩個不同比例的 Y 軸，讓不相關的趨勢看起來有關聯。

```text
左 Y 軸：Sales (0-1000)
右 Y 軸：Temperature (20-25°C)

「看！氣溫和銷售量完美相關！」
（其實只是比例調整後的巧合）
```

### 4. 3D 效果

3D 圖表看起來很酷，但會扭曲資料的視覺比例。

### 5. 面積 vs 長度

用圓形面積來表示數值時，人們會混淆面積和直徑。

```text
A = 100, B = 200

如果用圓形面積表示：
  A 的半徑 = 10
  B 的半徑 = 14.14（√2 倍）

視覺上 B 看起來只比 A 大一點，但實際上是 2 倍。
```

## 如何正確呈現 Benchmark 結果

### 規則 1: Y 軸從零開始（除非有好理由）

唯一的例外是當數據範圍真的很小，而且你明確標註了這一點。

```text
OK: 「注意：Y 軸從 950 開始，以顯示細微差異」
NOT OK: 偷偷從非零開始，希望沒人注意
```

### 規則 2: 顯示不確定性

永遠要有 error bars。沒有 error bars 的 bar chart 是不完整的。

```text
Performance (ms)
                Mean   [95% CI]
Algorithm A:    100    ████████████████████├──┤
Algorithm B:     95    ███████████████████├────┤
```

如果 error bars 重疊，差異可能不顯著。

### 規則 3: 標明樣本數

```text
「N = 1000 runs, 95% confidence interval」
```

一張圖可能來自 10 次測試或 10,000 次測試，意義完全不同。

### 規則 4: 提供 Raw Data 或 Distribution

平均值會隱藏很多資訊。如果可能，展示完整的 distribution：

```text
Latency Distribution (μs)

Count
   │
50 ┤          ████
   │        ██████
   │       ████████
   │      ██████████
   │     ████████████
   │   ██████████████
   │  ████████████████  ▪
   │ ████████████████████▪▪▪
   └──┬────┬────┬────┬────┬────
     0    50  100  150  200  250+
               Latency (μs)
```

這張 histogram 告訴你：大部分 request 在 100μs 完成，但有 tail latency 到 250μs。單看 mean（比如 95μs）會錯過這些資訊。

## 選擇正確的圖表類型

不同類型的數據需要不同的視覺化方式。

### Bar Chart：比較離散類別

適合：比較不同演算法、不同系統、不同配置

```text
Throughput (ops/sec)

Algorithm A  ████████████████████████  2400
Algorithm B  ██████████████████  1800
Algorithm C  ██████████████████████████████  3000
```

**注意**：bar chart 適合比較「獨立」的類別，不適合顯示趨勢。

### Line Chart：顯示趨勢

適合：隨時間變化、隨參數變化的數據

```text
Latency vs Data Size

Latency
(ms)
  │                                    ●
  │                               ●
  │                          ●
  │                     ●
  │                ●
  │           ●
  │      ●
  │ ●
  └────────────────────────────────
    1KB   10KB   100KB   1MB   10MB
              Data Size
```

**注意**：line chart 暗示數據點之間有連續性。如果你的數據是離散的，用 bar chart。

### Scatter Plot：顯示相關性或分布

適合：兩個變數之間的關係、每次 run 的結果

```text
Latency vs Throughput

Latency
  │  ●
  │    ●  ●
  │      ●●●
  │        ●●●●
  │          ●●●●
  │            ●●●
  │              ●●
  │                ●
  └──────────────────────
                  Throughput
```

### Box Plot：顯示分布和比較

適合：比較多組數據的分布

```text
Latency by Configuration

           Config A      Config B      Config C
              │             │              │
              ○             │              │    ← outlier
              │             │              │
           ┌──┴──┐       ┌──┴──┐        ┌──┴──┐
           │     │       │     │        │     │
           ├─────┤       ├─────┤        ├─────┤  ← median
           │     │       │     │        │     │
           └──┬──┘       └──┬──┘        └──┬──┘
              │             │              │
              │             ○              │    ← outlier
```

Box plot 顯示：median（中線）、quartiles（box）、range（whiskers）、outliers（點）。

### Heatmap：多維度數據

適合：兩個參數對效能的影響

```text
Throughput Heatmap

Thread Count
         1    2    4    8    16
      ┌────┬────┬────┬────┬────┐
  1KB │ ░░ │ ▒▒ │ ▓▓ │ ▓▓ │ ▒▒ │
      ├────┼────┼────┼────┼────┤
 10KB │ ░░ │ ▒▒ │ ▓▓ │ ██ │ ▓▓ │
      ├────┼────┼────┼────┼────┤
100KB │ ░░ │ ▒▒ │ ▓▓ │ ██ │ ██ │
      └────┴────┴────┴────┴────┘
Buffer
Size         ░ Low  ▒ Med  ▓ High  █ Best
```

## Log Scale：何時使用

當數據跨越多個數量級時，linear scale 會讓小的值看不見。

```text
Linear Scale:
Algorithm A  █  1 ms
Algorithm B  ██████████████████████████████████████████████████  1000 ms

Log Scale:
Algorithm A  ██████████  1 ms
Algorithm B  ██████████████████████████████████████████████████  1000 ms
                   (3 orders of magnitude difference)
```

**何時使用 Log Scale**:
- 數據跨越 2 個以上的數量級
- 關心的是「倍數」而不是「絕對差異」
- 比較不同規模的資料（如 latency percentiles: p50, p99, p99.9）

**注意**：Log scale 會讓大的差異看起來比較小。確保你的讀者理解這是 log scale。

## 比較的公平性

### 相同條件

比較必須在相同條件下進行。如果你改變了多個變數，你不知道差異來自哪裡。

```text
Bad:
「Algorithm A on Intel Xeon vs Algorithm B on AMD EPYC」

Good:
「Algorithm A vs Algorithm B, both on Intel Xeon E5-2690」
```

### Baseline 的選擇

選擇什麼作為 baseline 會影響解讀。

```text
Scenario 1: A is baseline
  A: 1.00x (baseline)
  B: 1.35x faster

Scenario 2: B is baseline
  A: 0.74x (26% slower)
  B: 1.00x (baseline)
```

同樣的數據，不同的敘述。選擇一個合理的 baseline（通常是「現有系統」或「業界標準」）並保持一致。

### 避免 Cherry-picking

不要只展示對你有利的測試案例。

```text
Bad:
「Our system is 3x faster! (on one specific workload that we optimized for)」

Good:
「Our system is 3x faster on workload A, 1.2x faster on workload B,
 and 0.9x (10% slower) on workload C」
```

誠實地報告所有結果，包括你比較差的地方。

## Benchmark Report 的結構

一份完整的 benchmark report 應該包含：

### 1. Executive Summary

一段話總結最重要的發現。給沒時間看完整報告的人。

### 2. 測試環境

```markdown
## Test Environment

- **Hardware**: Intel Xeon E5-2690 v4 @ 2.6GHz, 128GB RAM
- **OS**: Ubuntu 22.04 LTS, kernel 5.15.0
- **Compiler**: GCC 11.2 with -O3
- **Date**: 2024-01-15
```

### 3. 測試方法

- 跑了幾次？
- Warm-up 幾次？
- 如何處理 outliers？
- 統計方法是什麼？

### 4. 結果

圖表 + 數字表格。圖表給視覺印象，表格給精確數字。

### 5. 分析

解釋結果。為什麼 A 比 B 快？瓶頸在哪裡？

### 6. Limitations

誠實說明測試的限制。

```markdown
## Limitations

- Tests performed on a single machine; results may vary on different hardware
- Only tested with synthetic workloads; real-world performance may differ
- Memory-bound workloads not covered in this benchmark
```

### 7. Raw Data

提供原始數據供讀者自己分析（附錄或 link）。

## 實用工具

### 簡單圖表：gnuplot

```gnuplot
set terminal png size 800,600
set output 'benchmark.png'
set title 'Algorithm Performance'
set xlabel 'Data Size'
set ylabel 'Time (ms)'
set style data linespoints
plot 'data.txt' using 1:2 title 'Algorithm A', \
     'data.txt' using 1:3 title 'Algorithm B'
```

### 統計圖表：Python + matplotlib

```python
import matplotlib.pyplot as plt
import numpy as np

data_a = [100, 102, 98, 105, 97, ...]
data_b = [95, 93, 97, 94, 96, ...]

fig, ax = plt.subplots()
bp = ax.boxplot([data_a, data_b], labels=['Algorithm A', 'Algorithm B'])
ax.set_ylabel('Latency (μs)')
ax.set_title('Latency Comparison')
plt.savefig('comparison.png', dpi=150)
```

### Interactive：Jupyter Notebook

用 Jupyter Notebook 可以把程式碼、數據、圖表、分析文字放在一起，方便重現和分享。

## 回到 Mark 的故事

那次失敗之後，我們團隊建立了一套視覺化標準：

1. **Y 軸從零開始**（除非明確標註）
2. **永遠有 error bars**
3. **標明樣本數和測試環境**
4. **提供 raw data**
5. **誠實報告所有結果，包括不好的**

六個月後，我們又有機會向同一個客戶做簡報。這次我們的圖表看起來沒那麼「impressive」，但客戶的技術總監說：

「這才是我想看的數據呈現方式。你們的改進是 35%，圖表清楚地顯示就是 35%，不多不少。這讓我相信你們的其他數據也是可信的。」

我們拿到了那個合約。

## Summary

正確呈現 benchmark 結果和正確測量一樣重要。本章涵蓋了：

**避免誤導性圖表**
- 不要截斷 Y 軸（除非明確標註）
- 不要 cherry-pick 數據範圍
- 避免 3D 效果和誤導性的面積比較

**正確的視覺化**
- 永遠顯示 error bars
- 標明樣本數和測試條件
- 提供 raw data 或 distribution

**選擇正確的圖表**
- Bar chart: 比較離散類別
- Line chart: 顯示趨勢
- Scatter plot: 相關性
- Box plot: 分布比較
- Heatmap: 多維度數據

**公平比較**
- 相同條件下比較
- 選擇合理的 baseline
- 報告所有結果，不只是好的

**完整的報告**
- Executive summary
- 測試環境和方法
- 結果和分析
- Limitations
- Raw data

