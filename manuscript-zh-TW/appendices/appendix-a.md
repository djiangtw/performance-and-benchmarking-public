# 附錄 A：Benchmark 自動化

---

> "If you can't automate it, you can't scale it."
> — DevOps Proverb

## 為什麼需要自動化

手動執行 benchmark 有幾個問題：

```text
問題：
1. 人為錯誤（忘記設定環境、參數錯誤）
2. 不可重現（每次執行條件不同）
3. 耗時（需要人工等待和記錄）
4. 難以追蹤（結果散落各處）

解決方案：
  自動化 benchmark 流程
  整合到 CI/CD pipeline
  自動偵測效能回歸
```

## CI/CD 整合

### GitHub Actions 範例

```yaml
# .github/workflows/benchmark.yml
name: Performance Benchmark

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * *'  # 每天凌晨 2 點

jobs:
  benchmark:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup environment
      run: |
        # 固定 CPU 頻率（如果可能）
        sudo cpupower frequency-set -g performance || true
        
        # 停用 turbo boost
        echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo || true
    
    - name: Build
      run: |
        mkdir build && cd build
        cmake -DCMAKE_BUILD_TYPE=Release ..
        make -j$(nproc)
    
    - name: Run benchmarks
      run: |
        cd build
        ./benchmark --benchmark_format=json > benchmark_results.json
    
    - name: Upload results
      uses: actions/upload-artifact@v4
      with:
        name: benchmark-results
        path: build/benchmark_results.json
    
    - name: Compare with baseline
      run: |
        python scripts/compare_benchmarks.py \
          --baseline baseline.json \
          --current build/benchmark_results.json \
          --threshold 5
```

### 專用 Benchmark Runner

對於嚴肅的效能測試，建議使用專用機器：

```yaml
# 使用 self-hosted runner
jobs:
  benchmark:
    runs-on: [self-hosted, benchmark-machine]
    
    steps:
    - name: Ensure isolation
      run: |
        # 確保沒有其他程序運行
        sudo systemctl stop cron
        sudo systemctl stop unattended-upgrades
        
        # 設定 CPU affinity
        taskset -c 0-3 ./benchmark
```

## Google Benchmark 整合

### 基本設定

```cpp
#include <benchmark/benchmark.h>

static void BM_VectorPushBack(benchmark::State& state) {
    for (auto _ : state) {
        std::vector<int> v;
        for (int i = 0; i < state.range(0); ++i) {
            v.push_back(i);
        }
    }
    state.SetComplexityN(state.range(0));
}

BENCHMARK(BM_VectorPushBack)
    ->Range(8, 8<<10)
    ->Complexity(benchmark::oN);

BENCHMARK_MAIN();
```

### JSON 輸出

```bash
# 輸出 JSON 格式
./benchmark --benchmark_format=json --benchmark_out=results.json

# 輸出範例
{
  "context": {
    "date": "2024-01-15T10:30:00+08:00",
    "host_name": "benchmark-server",
    "executable": "./benchmark",
    "num_cpus": 8,
    "mhz_per_cpu": 3600,
    "cpu_scaling_enabled": false
  },
  "benchmarks": [
    {
      "name": "BM_VectorPushBack/8",
      "real_time": 45.2,
      "cpu_time": 44.8,
      "iterations": 15234567
    }
  ]
}
```

### 比較工具

```bash
# 使用 Google Benchmark 的比較工具
pip install google-benchmark

# 比較兩次執行結果
compare.py benchmarks baseline.json current.json

# 輸出
Benchmark                    Time       CPU
--------------------------------------------
BM_VectorPushBack/8        -0.05     -0.04
BM_VectorPushBack/64       +0.12     +0.11  # 警告：效能下降
BM_VectorPushBack/512      -0.02     -0.03
```

## 效能回歸偵測

### 統計方法

```python
import numpy as np
from scipy import stats

def detect_regression(baseline, current, threshold=0.05, alpha=0.05):
    """
    使用統計檢定偵測效能回歸
    
    Args:
        baseline: 基準測量值列表
        current: 當前測量值列表
        threshold: 可接受的效能變化比例
        alpha: 顯著性水準
    
    Returns:
        (is_regression, p_value, change_percent)
    """
    # 計算變化百分比
    baseline_mean = np.mean(baseline)
    current_mean = np.mean(current)
    change_percent = (current_mean - baseline_mean) / baseline_mean * 100
    
    # 執行 t 檢定
    t_stat, p_value = stats.ttest_ind(baseline, current)
    
    # 判斷是否為顯著的效能回歸
    is_regression = (
        p_value < alpha and 
        change_percent > threshold * 100
    )
    
    return is_regression, p_value, change_percent


# 使用範例
baseline = [100.2, 101.5, 99.8, 100.1, 100.9]
current = [108.3, 109.1, 107.5, 108.8, 109.2]

is_reg, p, change = detect_regression(baseline, current)
print(f"Regression: {is_reg}, p-value: {p:.4f}, change: {change:.1f}%")
# Regression: True, p-value: 0.0001, change: 8.2%
```

### 自動化腳本

```python
#!/usr/bin/env python3
"""benchmark_compare.py - 比較 benchmark 結果並偵測回歸"""

import json
import sys
from pathlib import Path

def load_results(filepath):
    """載入 Google Benchmark JSON 結果"""
    with open(filepath) as f:
        data = json.load(f)
    return {b['name']: b for b in data['benchmarks']}

def compare_results(baseline_path, current_path, threshold=5.0):
    """比較兩個 benchmark 結果"""
    baseline = load_results(baseline_path)
    current = load_results(current_path)

    regressions = []
    improvements = []

    for name, curr in current.items():
        if name not in baseline:
            continue

        base = baseline[name]
        change = (curr['real_time'] - base['real_time']) / base['real_time'] * 100

        if change > threshold:
            regressions.append((name, change))
        elif change < -threshold:
            improvements.append((name, change))

    return regressions, improvements

def main():
    if len(sys.argv) != 4:
        print("Usage: benchmark_compare.py <baseline> <current> <threshold>")
        sys.exit(1)

    baseline_path = sys.argv[1]
    current_path = sys.argv[2]
    threshold = float(sys.argv[3])

    regressions, improvements = compare_results(
        baseline_path, current_path, threshold
    )

    if regressions:
        print("❌ Performance Regressions Detected:")
        for name, change in regressions:
            print(f"  {name}: +{change:.1f}%")
        sys.exit(1)

    if improvements:
        print("✅ Performance Improvements:")
        for name, change in improvements:
            print(f"  {name}: {change:.1f}%")

    print("✅ No regressions detected")
    sys.exit(0)

if __name__ == "__main__":
    main()
```

## 結果儲存與追蹤

### 資料庫儲存

```python
import sqlite3
from datetime import datetime

def init_db(db_path):
    """初始化 benchmark 資料庫"""
    conn = sqlite3.connect(db_path)
    conn.execute('''
        CREATE TABLE IF NOT EXISTS benchmarks (
            id INTEGER PRIMARY KEY,
            timestamp TEXT,
            commit_hash TEXT,
            benchmark_name TEXT,
            real_time REAL,
            cpu_time REAL,
            iterations INTEGER,
            UNIQUE(commit_hash, benchmark_name)
        )
    ''')
    conn.commit()
    return conn

def store_results(conn, commit_hash, results):
    """儲存 benchmark 結果"""
    timestamp = datetime.now().isoformat()

    for benchmark in results['benchmarks']:
        conn.execute('''
            INSERT OR REPLACE INTO benchmarks
            (timestamp, commit_hash, benchmark_name, real_time, cpu_time, iterations)
            VALUES (?, ?, ?, ?, ?, ?)
        ''', (
            timestamp,
            commit_hash,
            benchmark['name'],
            benchmark['real_time'],
            benchmark['cpu_time'],
            benchmark['iterations']
        ))

    conn.commit()

def get_history(conn, benchmark_name, limit=100):
    """獲取 benchmark 歷史"""
    cursor = conn.execute('''
        SELECT timestamp, commit_hash, real_time
        FROM benchmarks
        WHERE benchmark_name = ?
        ORDER BY timestamp DESC
        LIMIT ?
    ''', (benchmark_name, limit))

    return cursor.fetchall()
```

### 視覺化

```python
import matplotlib.pyplot as plt
import pandas as pd

def plot_benchmark_history(history, benchmark_name):
    """繪製 benchmark 歷史趨勢"""
    df = pd.DataFrame(history, columns=['timestamp', 'commit', 'time'])
    df['timestamp'] = pd.to_datetime(df['timestamp'])

    plt.figure(figsize=(12, 6))
    plt.plot(df['timestamp'], df['time'], marker='o')
    plt.xlabel('Date')
    plt.ylabel('Time (ns)')
    plt.title(f'Benchmark History: {benchmark_name}')
    plt.xticks(rotation=45)
    plt.tight_layout()
    plt.savefig(f'{benchmark_name}_history.png')
```

## 進階技巧

### 環境一致性檢查

```bash
#!/bin/bash
# check_environment.sh - 檢查 benchmark 環境

echo "=== Environment Check ==="

# CPU 頻率
echo "CPU Frequency:"
cat /proc/cpuinfo | grep "MHz" | head -1

# CPU Governor
echo "CPU Governor:"
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# Turbo Boost
echo "Turbo Boost:"
cat /sys/devices/system/cpu/intel_pstate/no_turbo 2>/dev/null || echo "N/A"

# 系統負載
echo "System Load:"
uptime

# 記憶體
echo "Memory:"
free -h

# 背景程序
echo "Background Processes:"
ps aux | wc -l
```

### 多次執行與統計

```yaml
# 在 CI 中多次執行
- name: Run benchmarks (multiple iterations)
  run: |
    for i in {1..5}; do
      ./benchmark --benchmark_format=json > results_$i.json
    done

    # 合併結果
    python scripts/merge_results.py results_*.json > final_results.json
```

### 效能預算

```yaml
# performance_budget.yaml
benchmarks:
  BM_VectorPushBack/1024:
    max_time_ns: 50000
    max_memory_kb: 100

  BM_HashTableLookup:
    max_time_ns: 100

  BM_SortArray/10000:
    max_time_ns: 1000000
```

```python
def check_budget(results, budget):
    """檢查是否超出效能預算"""
    violations = []

    for name, limits in budget['benchmarks'].items():
        if name not in results:
            continue

        result = results[name]

        if 'max_time_ns' in limits:
            if result['real_time'] > limits['max_time_ns']:
                violations.append(
                    f"{name}: {result['real_time']:.0f}ns > {limits['max_time_ns']}ns"
                )

    return violations
```

## Summary

Benchmark 自動化的關鍵要素：

### 自動化 CI/CD 整合

- GitHub Actions / GitLab CI
- 專用 benchmark runner
- 環境一致性

### 自動回歸偵測

- 統計檢定
- 閾值設定
- 自動警報

### 結果管理與追蹤

- 資料庫儲存
- 歷史追蹤
- 視覺化

### 自動化最佳實踐

- 多次執行取統計值
- 固定環境設定
- 效能預算
- 自動化報告
