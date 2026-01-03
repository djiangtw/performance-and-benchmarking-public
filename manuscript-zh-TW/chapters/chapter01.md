# 第一章：為什麼 Benchmarking 這麼難

**Part I: 基礎篇**

---

> "There are three kinds of lies: lies, damned lies, and benchmarks."
> — Adapted from Benjamin Disraeli

## 產品發布前的那場會議

那是產品發布前兩週的星期一早上，我坐在會議室裡，聽著 marketing 經理 Kevin 描述他需要什麼。

「我們需要一些效能數據，」他說，「用來放在產品規格表和新聞稿上。客戶想知道我們的新晶片比上一代快多少。」

聽起來很合理。我是負責效能分析的工程師，這本來就是我的工作。

「沒問題，」我說，「我可以跑一些 benchmark，大概需要一週時間做完整分析。」

Kevin 皺了皺眉頭：「一週？我們只需要幾個數字而已。上次 Tony 只花了一天就給我們數據了。」

Tony 是上一代產品的負責人，現在已經離開公司了。我找到了他留下的 benchmark 腳本，決定先跑一遍看看。

結果讓我震驚。

## 那些「漂亮」的數字

Tony 的腳本跑出來的結果是這樣的：

```text
新晶片 vs 舊晶片效能比較
==========================
整數運算：    +47%
浮點運算：    +62%
記憶體頻寬：  +35%
綜合得分：    +48%
```

太完美了。每個數字都是正成長，而且幅度剛好在「impressive but believable」的範圍內。

但我注意到了幾個奇怪的地方：

1. **沒有 variance 數據** — 每個測試只有一個數字，沒有標準差
2. **沒有測試環境說明** — 不知道是在什麼條件下跑的
3. **沒有 raw data** — 只有最終結論，沒有原始數據

我決定深入調查。

## 重跑一次看看

我用相同的 benchmark 程式重跑了十次。結果：

```text
Run 1:   +52%
Run 2:   +31%
Run 3:   +47%
Run 4:   +68%
Run 5:   +29%
Run 6:   +41%
Run 7:   +55%
Run 8:   +33%
Run 9:   +44%
Run 10:  +38%
```

Variance 大得驚人。最高 +68%，最低 +29%，差了超過兩倍。

Tony 報告的 +47% 確實在這個範圍內，但他只跑了一次，剛好跑到一個比較好的數字。這不是造假，但也不能說是準確。

更糟的是，當我檢查測試環境時，發現：

- 新晶片是在 **25°C 空調房** 測的
- 舊晶片是在 **35°C 普通辦公室** 測的
- 新晶片跑測試前 **剛重開機**
- 舊晶片跑測試前 **已經運行了三天**

這根本不是公平比較。

## 我可以讓數字變成任何你想要的

那天晚上，我做了一個實驗。我想知道，如果我刻意操縱測試條件，我能讓效能差距變成多少？

**最佳情況**（對新晶片有利的條件）：

- 新晶片：冷機、剛重開機、關閉所有背景程式、CPU frequency 設為最高
- 舊晶片：熱機、運行多天、開啟多個背景程式、CPU frequency 設為省電模式

結果：**+89%**

**最差情況**（對新晶片不利的條件）：

- 條件反過來

結果：**+12%**

同樣的硬體，同樣的 benchmark 程式，效能差距可以從 **+12% 到 +89%**，全看你怎麼設定測試環境。

這就是 benchmarking 的可怕之處：**數字不會說謊，但數字可以被操縱。**

## 我跟 Kevin 說了實話

第二天，我約了 Kevin 開會。

「我有好消息和壞消息，」我說。

「先說壞消息。」

「之前的 +47% 數據不可靠。測試環境不一致，而且沒有做統計分析。如果我們發布這個數字，可能會被技術媒體質疑。」

Kevin 的臉色不太好看：「那好消息呢？」

「好消息是，新晶片確實比較快。在控制變數的公平測試下，效能提升大約在 **+25% 到 +35%** 之間，95% confidence interval。這個數字我們可以defend。」

Kevin 沉默了一會兒：「+25% 聽起來沒有 +47% 那麼 impressive。」

「但 +25% 是真的，+47% 是運氣好跑到的一次結果。」

最後，我們用了 **+30%** 這個數字（在 confidence interval 中間），並且在產品規格表上加了一行小字說明測試條件。

這個決定讓我學到了一課：**誠實的 benchmark 可能沒那麼漂亮，但至少不會在之後被打臉。**

## 為什麼 Benchmarking 這麼難

這個經歷讓我理解了 benchmarking 的根本困難：**太多因素會影響測量結果，而我們的直覺往往會忽略這些因素。**

讓我列出影響 benchmark 結果的六個主要因素：

### 1. 系統雜訊 (System Noise)

你的電腦從來不會只做一件事。背景程式、kernel threads、中斷處理，都在爭奪 CPU 時間。

```bash
$ perf stat -r 10 ./my_benchmark

Performance counter stats for './my_benchmark' (10 runs):

    1,234,567 cycles    ( +- 15.2% )
```

光是系統雜訊就可以造成 15% 的 variance。而且這還是在「安靜」的系統上。

### 2. CPU Frequency Scaling

現代 CPU 不會用固定頻率運作。冷的時候 boost，熱的時候降頻，閒置時省電。

```text
Run 1 (冷機):   1,000 微秒 @ 4.2 GHz
Run 2 (溫機):   1,150 微秒 @ 3.8 GHz
Run 3 (熱機):   1,400 微秒 @ 3.2 GHz
```

你的 benchmark 可能在測量 thermal management，而不是你的程式碼。

### 3. Cache 狀態

CPU cache 不會在每次測試之間重置。之前的操作會留下資料在 cache 裡，影響後續的測量。

```text
第一次執行 (cold cache):   5,000 cycles
第二次執行 (warm cache):   500 cycles
```

差了 10 倍，只因為 cache 狀態不同。

### 4. 記憶體配置 (Memory Layout)

你的資料落在記憶體的哪個位置會影響效能。由於 Address Space Layout Randomization (ASLR)，同一個程式每次執行的記憶體配置可能不同。

### 5. Branch Prediction

現代 CPU 會預測分支。第一次跑 loop 的時候，預測是錯的。後續的 iteration 會受益於學習到的 pattern。

### 6. Compiler 優化

Compiler 可能會把你的 benchmark 整個優化掉：

```c
int sum = 0;
for (int i = 0; i < 1000000; i++) {
    sum += expensive_function(i);
}
// 如果 'sum' 從來沒被使用，compiler 可能會移除整個 loop
```

你的「benchmark」可能只是在測量一個空的 loop。

## 統計學基礎：你必須知道的三件事

看完這六個因素，你應該理解為什麼單次測量是不夠的。現在讓我介紹三個每個效能工程師都應該知道的統計概念。

### Mean（平均值）：最常見的謊言

Mean 是最常用的統計量，也往往是最誤導人的。

考慮這兩組 benchmark 結果：

```text
Benchmark A: 100, 100, 100, 100, 100
Mean: 100 微秒

Benchmark B: 50, 50, 50, 50, 300
Mean: 100 微秒
```

同樣的 mean，完全不同的行為。Benchmark B 有 tail latency 問題，但 mean 把它藏起來了。

**教訓**：永遠不要只報告 mean。一定要包含 variance 或 percentiles。

### Variance 和 Standard Deviation

Variance 測量你的數據有多分散。Standard deviation（σ）是 variance 的平方根，單位和你的測量一樣。

```text
Benchmark A: σ = 0 微秒（完全一致）
Benchmark B: σ = 100 微秒（高 variance）
```

經驗法則：如果 σ 超過 mean 的 5%，你的測量太 noisy 了。

### Confidence Interval

當你說「我的優化快了 15%」，你有多確定？

Confidence interval 告訴你真實值可能落在哪個範圍。95% confidence interval 的意思是：如果你重複這個實驗 100 次，其中 95 次的結果會包含真實值。

```text
效能提升: 15% (95% CI: 8% 到 22%)
```

這是說：「我有 95% 的信心，真正的效能提升在 8% 到 22% 之間。」

如果你的 confidence interval 跨越零，你根本不能宣稱有任何改進：

```text
效能提升: 5% (95% CI: -3% 到 13%)
```

這可能只是 noise，不是真正的 signal。

## 我需要跑多少次？

最常見的問題之一：benchmark 應該跑幾次？

答案取決於 variance。這是一個實用的方法：

**Step 1**: 先跑 10 次，計算 standard deviation。

**Step 2**: 用這個公式估算需要的樣本數：

```text
n = (z × σ / E)²

其中：
  n = 需要的樣本數
  z = 1.96（對於 95% confidence）
  σ = standard deviation
  E = 可接受的誤差範圍
```

**例子**：你的 benchmark 有 σ = 100 微秒，你想要誤差在 ±10 微秒以內：

```text
n = (1.96 × 100 / 10)² = 384 個樣本
```

你需要大約 400 次測試才能得到可靠的結果。

**Step 3**: 如果跑不了這麼多次，就放寬誤差範圍，或者減少 variance（控制測試環境）。

## Warm-up：隱藏的必要步驟

看看當我連續跑 100 次 benchmark 並畫出結果時會發生什麼：

```text
Run   時間 (μs)
1     5,234    ← 冷啟動
2     3,891
3     2,456
4     1,234
5     1,198
...
50    1,201
100   1,199    ← 穩定狀態
```

前幾次是 outliers — JIT compilation、cache warming、branch predictor training。這些不代表穩定狀態的效能。

**解法**：一定要有 warm-up runs，然後丟掉這些數據：

```c
// Warm-up phase（丟掉這些）
for (int i = 0; i < WARMUP_RUNS; i++) {
    run_benchmark();
}

// Measurement phase（保留這些）
for (int i = 0; i < MEASURED_RUNS; i++) {
    times[i] = run_benchmark();
}
```

要跑多少 warm-up？夠多到後續的結果穩定下來。畫圖看看，你會看到它什麼時候收斂。

## 回到那場會議

回想產品發布前的那場會議，如果我用正確的方法分析 Tony 的數據：

```text
Tony 的方法（1 次測試）:
  結果: +47%
  Confidence: 未知
  可重現性: 無法確認

正確的方法（100 次測試，控制環境）:
  Mean: +30%
  σ: 4.2%
  95% CI: [+25%, +35%]
  可重現性: ✓
```

+47% 變成了 +30%。聽起來沒那麼 impressive，但這是真的。

更重要的是，這個數字可以 defend。當技術媒體或競爭對手質疑時，我們可以拿出完整的測試方法和原始數據。

**這就是正確 benchmarking 的價值：不是為了得到更漂亮的數字，而是為了得到可信的數字。**

## 可靠 Benchmarking 的準則

根據這些經驗，這是我的準則：

### 準則 1: 控制環境

```bash
# 關閉 CPU frequency scaling
sudo cpupower frequency-set -g performance

# 關閉 turbo boost
echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost

# 固定 CPU core
taskset -c 2 ./benchmark  # 綁定到 core 2
```

### 準則 2: Warm-up 之後再測量

一定要丟掉前面的 runs。數量取決於你的 workload — 測量到結果穩定為止。

### 準則 3: 報告 Variance，不只是 Mean

```text
✗ 不好:  "Latency: 1.2 ms"
✓ 好:    "Latency: 1.2 ms (σ = 0.1 ms, n = 1000)"
```

### 準則 4: 比較時使用 Confidence Interval

不要說「A 比 B 快 15%」。說「A 比 B 快 15% (95% CI: 10% 到 20%)」。

### 準則 5: 對大幅改進保持懷疑

如果你的優化顯示 10 倍改進，再三檢查所有東西。你很可能犯了測量錯誤。

## Summary

Benchmarking 之所以難，是因為現實世界很混亂。CPU 會改變頻率，cache 會保留舊資料，背景程式會偷走 cycles，而我們在 Big-O 上訓練出來的直覺經常失效。

要正確地 benchmark：

- **測量多次**並計算 variance
- **Warm up** 之後再測量
- **報告不確定性**，用 confidence interval
- **控制環境**以減少 noise
- **對自己的結果保持懷疑**
