# 第三十五章：CI/CD for Performance

**Part IX: 綜合篇**

---

> "What gets measured gets managed."
> — Peter Drucker

> "What gets automated gets repeated."
> — DevOps wisdom

## 那個「沒人發現」的效能退化

六個月前，我們的 API latency 是 50ms。

今天，它是 150ms。

沒有人注意到。沒有警報。沒有 ticket。

怎麼會這樣？

我 git log 了一下，發現這六個月有 847 個 commits。每個 commit 平均讓效能退化 0.12 ms——人類感知不到的差異。

但累積起來：847 × 0.12ms = 100ms。

這就是「漸進式效能退化」（Gradual Performance Regression）的恐怖之處。就像溫水煮青蛙，每天只慢一點點，直到有一天客戶開始抱怨。

解法？**把效能測試整合到 CI/CD pipeline 中**，讓每個 commit 都經過效能檢查。

## 為什麼需要 Performance CI/CD

```text
┌─────────────────────────────────────────────────────────────────┐
│                     Why Automate Performance Testing?           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Catch regressions early                                     │
│     └── 在 PR merge 前發現問題，不要等到 production             │
│                                                                 │
│  2. Track trends over time                                      │
│     └── 歷史數據能揭示漸進式退化                                │
│                                                                 │
│  3. Reproducible measurements                                   │
│     └── 固定環境，消除「在我機器上很快」的爭議                  │
│                                                                 │
│  4. Shift left                                                  │
│     └── 早發現、早修復、成本低                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## The Performance CI Pipeline

一個完整的效能 CI pipeline 包含以下階段：

```text
┌──────────────────────────────────────────────────────────────────┐
│                    Performance CI Pipeline                       │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐      │
│   │ Trigger │───▶│ Setup   │───▶│ Run     │───▶│ Compare │      │
│   │ (PR)    │    │ Env     │    │ Bench   │    │ Results │      │
│   └─────────┘    └─────────┘    └─────────┘    └─────────┘      │
│                                        │              │          │
│                                        ▼              ▼          │
│                                  ┌─────────┐    ┌─────────┐      │
│                                  │ Store   │    │ Report  │      │
│                                  │ Data    │    │ (PR)    │      │
│                                  └─────────┘    └─────────┘      │
│                                        │                         │
│                                        ▼                         │
│                                  ┌─────────┐                     │
│                                  │ Alert   │                     │
│                                  │ (Slack) │                     │
│                                  └─────────┘                     │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## Step 1: 專用測試環境

**這是最重要的一步**。

### 為什麼不能用 GitHub-hosted Runners？

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Shared vs Dedicated Infrastructure           │
├────────────────────────────────────┬────────────────────────────┤
│         Shared Cloud Runner        │      Dedicated Machine     │
├────────────────────────────────────┼────────────────────────────┤
│ ❌ CPU "steal time" 不可控         │ ✅ 完全控制硬體資源        │
│ ❌ 其他 tenant 的干擾              │ ✅ 無外部干擾              │
│ ❌ 每次 VM 配置可能不同            │ ✅ 環境完全一致            │
│ ❌ 無法固定 CPU 頻率               │ ✅ 可以鎖定 turbo, governor│
│ ❌ Variance 高達 20-50%            │ ✅ Variance 可控制在 1-3%  │
└────────────────────────────────────┴────────────────────────────┘
```

### 環境設定腳本

```bash
#!/bin/bash
# setup_perf_env.sh - 設定效能測試環境

# 1. 固定 CPU 頻率
sudo cpupower frequency-set -g performance
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo

# 2. 關閉 ASLR
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# 3. 清除 page cache
sync && echo 3 | sudo tee /proc/sys/vm/drop_caches

# 4. 設定 CPU affinity (隔離 cores 2-3 給測試)
echo "Benchmark will run on isolated CPUs 2-3"

# 5. 驗證設定
echo "Environment configured:"
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /proc/sys/kernel/randomize_va_space
```

## Step 2: Benchmark Suite 設計

不是所有測試都適合放在 CI 中。需要平衡：

| 類型 | 時間 | 用途 |
| ---- | ---- | ---- |
| Smoke tests | < 1 min | 每個 commit，快速反饋 |
| Core benchmarks | 5-15 min | 每個 PR，關鍵路徑 |
| Full suite | 30-60 min | Nightly，完整覆蓋 |
| Soak tests | 數小時 | Weekly，找 memory leak |

### Benchmark 代碼範例（Go）

```go
// benchmark_test.go
func BenchmarkHashLookup(b *testing.B) {
    table := buildHashTable(10000)
    keys := generateRandomKeys(1000)
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        for _, key := range keys {
            _ = table.Get(key)
        }
    }
}

func BenchmarkListTraversal(b *testing.B) {
    list := buildLinkedList(10000)

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        sum := 0
        for node := list.Head; node != nil; node = node.Next {
            sum += node.Value
        }
    }
}
```

## Step 3: 結果比較與閾值

### 比較策略

有兩種主要的比較方式：

| 策略 | 優點 | 缺點 |
| ---- | ---- | ---- |
| vs. Baseline | 穩定，不受 main branch 影響 | 需要維護 baseline |
| vs. Main branch | 自動更新，反映最新狀態 | Main 如果退化，會「正常化」 |

**推薦**：兩者結合。與 main 比較做 PR check，與 baseline 比較做長期追蹤。

### 設定閾值

```yaml
# .github/perf-thresholds.yml
thresholds:
  # 相對於 baseline 的變化
  regression_threshold: 5%    # 超過 5% 退化就 fail
  improvement_threshold: 10%  # 超過 10% 改善要人工確認

  # 絕對值限制
  max_latency_p99: 100ms
  min_throughput: 1000 req/s

  # 統計顯著性
  min_samples: 30
  confidence_level: 0.95
```

### 統計顯著性檢驗

不要只比較平均值！使用統計檢驗來判斷差異是否顯著：

```python
from scipy import stats

def is_significant_regression(baseline, current, threshold=0.05):
    """
    使用 Mann-Whitney U test 判斷是否有顯著退化
    """
    # Mann-Whitney U test (non-parametric)
    statistic, p_value = stats.mannwhitneyu(
        baseline, current,
        alternative='less'  # 測試 current > baseline (退化)
    )

    if p_value < threshold:
        # 計算效果大小
        median_diff = np.median(current) - np.median(baseline)
        pct_diff = median_diff / np.median(baseline) * 100
        return True, pct_diff, p_value

    return False, 0, p_value
```

## Step 4: GitHub Actions 整合

### 完整的 Workflow 範例

```yaml
# .github/workflows/performance.yml
name: Performance Tests

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  schedule:
    - cron: '0 2 * * *'  # Nightly at 2 AM

jobs:
  benchmark:
    runs-on: [self-hosted, perf-runner]  # 專用 runner

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # 需要完整歷史來比較

      - name: Setup environment
        run: |
          sudo ./scripts/setup_perf_env.sh

      - name: Build
        run: |
          make build-release

      - name: Run benchmarks
        run: |
          ./scripts/run_benchmarks.sh --output results.json

      - name: Compare with baseline
        id: compare
        run: |
          python scripts/compare_results.py \
            --current results.json \
            --baseline benchmarks/baseline.json \
            --threshold 5 \
            --output comparison.md

      - name: Comment on PR
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const body = fs.readFileSync('comparison.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: body
            });

      - name: Store results
        run: |
          python scripts/store_results.py \
            --results results.json \
            --commit ${{ github.sha }}

      - name: Fail on regression
        if: steps.compare.outputs.regression == 'true'
        run: exit 1
```

### PR Comment 範例

```markdown
## 📊 Performance Report

**Commit**: abc123
**Compared to**: main (def456)

### Summary

| Benchmark | Before | After | Change | Status |
|-----------|--------|-------|--------|--------|
| HashLookup | 145 ns | 142 ns | -2.1% | ✅ |
| ListTraversal | 890 ns | 1,250 ns | +40.4% | ❌ |
| JSONParse | 12.3 μs | 12.1 μs | -1.6% | ✅ |

### ⚠️ Regression Detected

`ListTraversal` shows a **40.4% regression** (p < 0.001).

<details>
<summary>Details</summary>

- Before: median=890ns, stddev=45ns, N=100
- After: median=1250ns, stddev=62ns, N=100
- Statistical test: Mann-Whitney U, p=0.00001

</details>

---
*Generated by Performance CI*
```

## Step 5: 長期追蹤與視覺化

### 儲存歷史數據

```python
# store_results.py
import json
import sqlite3
from datetime import datetime

def store_benchmark_results(results_file, commit_sha, db_path="perf.db"):
    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()

    cursor.execute('''
        CREATE TABLE IF NOT EXISTS benchmarks (
            id INTEGER PRIMARY KEY,
            timestamp TEXT,
            commit_sha TEXT,
            benchmark_name TEXT,
            metric TEXT,
            value REAL,
            unit TEXT
        )
    ''')

    with open(results_file) as f:
        results = json.load(f)

    timestamp = datetime.utcnow().isoformat()

    for bench in results['benchmarks']:
        cursor.execute('''
            INSERT INTO benchmarks
            (timestamp, commit_sha, benchmark_name, metric, value, unit)
            VALUES (?, ?, ?, ?, ?, ?)
        ''', (
            timestamp,
            commit_sha,
            bench['name'],
            'latency_median',
            bench['latency_median'],
            'ns'
        ))

    conn.commit()
    conn.close()
```

### 趨勢圖表

```text
HashLookup Latency (ns) - Last 30 Days

160 ┤
    │
150 ┤     ╭─╮
    │    ╭╯ ╰╮
140 ┤───╯    ╰──────────────────────────────────── baseline
    │
130 ┤                    ╭──────────────────────╮
    │                   ╭╯                      ╰─
120 ┤                  ╭╯
    │                 ╭╯
110 ┼─────────────────┴─────────────────────────────
    └──────────────────────────────────────────────▶
     Day 1                                    Day 30
```

## Step 6: 警報與通知

### Slack 通知範例

```python
# notify_slack.py
import requests

def send_regression_alert(webhook_url, benchmark, regression_pct, pr_url):
    message = {
        "blocks": [
            {
                "type": "header",
                "text": {
                    "type": "plain_text",
                    "text": "🚨 Performance Regression Detected"
                }
            },
            {
                "type": "section",
                "fields": [
                    {"type": "mrkdwn", "text": f"*Benchmark:*\n{benchmark}"},
                    {"type": "mrkdwn", "text": f"*Regression:*\n{regression_pct:.1f}%"}
                ]
            },
            {
                "type": "actions",
                "elements": [
                    {
                        "type": "button",
                        "text": {"type": "plain_text", "text": "View PR"},
                        "url": pr_url
                    }
                ]
            }
        ]
    }

    requests.post(webhook_url, json=message)
```

## 常見陷阱與解決方案

### 1. Flaky Benchmarks

```text
問題：同一個 commit，benchmark 結果每次都不同

解決方案：
- 增加 warm-up iterations
- 增加 sample size
- 使用 median 而非 mean
- 設定 variance 閾值，超過就重跑
```

### 2. 環境漂移

```text
問題：Runner 的 OS 更新後，baseline 失效

解決方案：
- 使用 Docker 容器固定環境
- 定期重新建立 baseline
- 記錄環境 fingerprint
```

### 3. 過度敏感

```text
問題：1% 的變化就觸發警報，太多 false positive

解決方案：
- 調高 threshold（5% 是合理起點）
- 使用統計顯著性檢驗
- 設定 cooldown period
```

### 4. 測試時間太長

```text
問題：完整 benchmark suite 要跑 2 小時

解決方案：
- 分層：smoke test (每 commit) + full suite (nightly)
- 只跑受影響的 benchmarks
- 平行化執行
```

## Summary

**Performance CI/CD Checklist**:

1. **Dedicated environment**: Use self-hosted runners with fixed configuration
2. **Layered testing**: Smoke tests for every commit, full suite nightly
3. **Statistical comparison**: Don't just compare means, use proper tests
4. **Automated reporting**: Comment on PRs with clear results
5. **Historical tracking**: Store data for trend analysis
6. **Smart alerting**: Balance sensitivity with noise

**The Key Insight**:

> Performance is not a feature you add at the end.
> It's a property you maintain continuously.

**The Goal**:

```text
Every commit is performance-tested.
Every regression is caught before merge.
Every trend is visible to the team.
```

接下來的附錄會補充工具、實作細節與進階主題，幫助你把這整套效能分析與 benchmarking 方法，真正落實在日常開發流程中。
