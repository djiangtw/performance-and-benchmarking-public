# 附錄 D：功耗與效能

---

> "Performance per watt is the new performance."
> — Intel

## 功耗效能基礎

### 為什麼功耗重要

```text
功耗重要的原因：

1. 資料中心
   - 電費是主要營運成本
   - 冷卻需求與功耗成正比
   - 電力供應限制

2. 行動裝置
   - 電池壽命
   - 熱設計限制
   - 使用者體驗

3. 嵌入式系統
   - 電池供電
   - 無風扇設計
   - 環境限制

4. 環境考量
   - 碳足跡
   - 能源效率法規
```

### 功耗組成

```text
處理器功耗組成：

1. 動態功耗 (Dynamic Power)
   P_dynamic = α × C × V² × f
   
   α = 活動因子
   C = 電容
   V = 電壓
   f = 頻率

2. 靜態功耗 (Static/Leakage Power)
   P_static = I_leak × V
   
   與溫度相關
   製程越小，漏電越嚴重

3. 總功耗
   P_total = P_dynamic + P_static
```

## RAPL (Running Average Power Limit)

RAPL 是 Intel 處理器的功耗監控介面。

### 讀取 RAPL

```bash
# 使用 powercap 介面
cat /sys/class/powercap/intel-rapl/intel-rapl:0/energy_uj

# 計算功耗
E1=$(cat /sys/class/powercap/intel-rapl/intel-rapl:0/energy_uj)
sleep 1
E2=$(cat /sys/class/powercap/intel-rapl/intel-rapl:0/energy_uj)
echo "Power: $(( (E2 - E1) / 1000000 )) W"
```

### RAPL 域

```text
RAPL 功耗域：

域                  說明
─────────────────────────────────────────────
Package (PKG)       整個 CPU 封裝
Core                CPU 核心
Uncore              非核心部分（L3 cache 等）
DRAM                記憶體控制器
GPU (如果有)        整合顯示卡
```

### 使用 perf 讀取

```bash
# 使用 perf 測量功耗
sudo perf stat -e power/energy-pkg/,power/energy-cores/,power/energy-ram/ \
    ./benchmark

# 輸出範例
Performance counter stats for './benchmark':
    45.23 Joules  power/energy-pkg/
    32.15 Joules  power/energy-cores/
    12.34 Joules  power/energy-ram/
    
    10.002345678 seconds time elapsed
```

### Python 讀取 RAPL

```python
import time
from pathlib import Path

class RAPLReader:
    def __init__(self):
        self.rapl_path = Path("/sys/class/powercap/intel-rapl")
        self.domains = self._find_domains()
    
    def _find_domains(self):
        domains = {}
        for d in self.rapl_path.glob("intel-rapl:*"):
            name = (d / "name").read_text().strip()
            domains[name] = d / "energy_uj"
        return domains
    
    def read_energy(self):
        """讀取所有域的能量（微焦耳）"""
        return {
            name: int(path.read_text())
            for name, path in self.domains.items()
        }
    
    def measure_power(self, duration=1.0):
        """測量功耗（瓦特）"""
        e1 = self.read_energy()
        time.sleep(duration)
        e2 = self.read_energy()
        
        return {
            name: (e2[name] - e1[name]) / duration / 1e6
            for name in e1
        }

# 使用
rapl = RAPLReader()
power = rapl.measure_power(1.0)
print(f"Package power: {power.get('package-0', 0):.2f} W")
```

## 效能功耗比

### GFLOPS/W

```text
GFLOPS/W 計算：

效能功耗比 = GFLOPS / Power (W)

範例：
  效能 = 100 GFLOPS
  功耗 = 50 W
  效率 = 100 / 50 = 2 GFLOPS/W
```

### 測量方法

```python
import subprocess
import time

def measure_efficiency(benchmark_cmd, duration=10):
    """測量效能功耗比"""
    rapl = RAPLReader()
    
    # 開始測量
    e1 = rapl.read_energy()
    t1 = time.time()
    
    # 執行 benchmark
    result = subprocess.run(
        benchmark_cmd,
        capture_output=True,
        text=True
    )
    
    # 結束測量
    t2 = time.time()
    e2 = rapl.read_energy()
    
    # 計算
    elapsed = t2 - t1
    energy_j = (e2['package-0'] - e1['package-0']) / 1e6
    power_w = energy_j / elapsed
    
    # 從 benchmark 輸出解析 GFLOPS
    # （取決於具體 benchmark）
    gflops = parse_gflops(result.stdout)
    
    efficiency = gflops / power_w
    
    return {
        'gflops': gflops,
        'power_w': power_w,
        'efficiency': efficiency
    }
```

## 熱節流 (Thermal Throttling)

### 什麼是熱節流

```text
熱節流機制：

當溫度超過閾值時，處理器會：
1. 降低頻率
2. 降低電壓
3. 跳過時脈週期

結果：
  - 效能下降
  - 功耗降低
  - 溫度穩定

問題：
  - Benchmark 結果不穩定
  - 無法達到標稱效能
```

### 監控溫度

```bash
# 使用 sensors
sudo apt install lm-sensors
sensors

# 輸出範例
coretemp-isa-0000
Core 0:       +65.0°C  (high = +100.0°C, crit = +110.0°C)
Core 1:       +67.0°C  (high = +100.0°C, crit = +110.0°C)

# 使用 /sys
cat /sys/class/thermal/thermal_zone*/temp
# 65000 (毫度)
```

### 偵測節流

```bash
# 使用 turbostat
sudo turbostat --interval 1

# 輸出範例
Core  CPU  Avg_MHz  Busy%  Bzy_MHz  TSC_MHz  IRQ  SMI  POLL  C1  C1E  C6
-     -    2345     45.2   3600     3600     1234 0    0     55  0   0
0     0    2400     48.5   3600     3600     456  0    0     52  0   0

# Bzy_MHz < 標稱頻率 = 可能節流
```

### Python 監控

```python
from pathlib import Path
import time

def monitor_thermal(duration=60, interval=1):
    """監控溫度和頻率"""
    results = []

    for _ in range(int(duration / interval)):
        # 讀取溫度
        temps = []
        for zone in Path("/sys/class/thermal").glob("thermal_zone*"):
            temp = int((zone / "temp").read_text()) / 1000
            temps.append(temp)

        # 讀取頻率
        freqs = []
        for cpu in Path("/sys/devices/system/cpu").glob("cpu[0-9]*"):
            freq_file = cpu / "cpufreq/scaling_cur_freq"
            if freq_file.exists():
                freq = int(freq_file.read_text()) / 1000  # MHz
                freqs.append(freq)

        results.append({
            'time': time.time(),
            'max_temp': max(temps),
            'avg_freq': sum(freqs) / len(freqs) if freqs else 0
        })

        time.sleep(interval)

    return results
```

## DVFS (Dynamic Voltage and Frequency Scaling)

### CPU 頻率控制

```bash
# 查看可用頻率
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies

# 查看當前頻率
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq

# 設定頻率（需要 root）
echo 2400000 | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_setspeed
```

### Governor 設定

```bash
# 查看可用 governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
# performance powersave ondemand conservative schedutil

# 設定 governor
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Benchmark 建議使用 performance
```

### 頻率對效能的影響

```text
頻率 vs 效能 vs 功耗：

頻率      相對效能    相對功耗    效率
─────────────────────────────────────────────
2.0 GHz   1.0x        1.0x        1.0x
2.5 GHz   1.25x       1.56x       0.80x
3.0 GHz   1.50x       2.25x       0.67x
3.5 GHz   1.75x       3.06x       0.57x

功耗 ∝ f³（因為 V 也隨 f 增加）
效率隨頻率下降
```

## GPU 功耗

### NVIDIA GPU

```bash
# 使用 nvidia-smi
nvidia-smi --query-gpu=power.draw --format=csv -l 1

# 詳細資訊
nvidia-smi dmon -s p

# 輸出範例
# gpu   pwr  gtemp  mtemp
    0   125W    65C    55C
```

### 使用 NVML

```python
import pynvml

pynvml.nvmlInit()
handle = pynvml.nvmlDeviceGetHandleByIndex(0)

# 讀取功耗
power = pynvml.nvmlDeviceGetPowerUsage(handle) / 1000  # mW -> W
print(f"GPU Power: {power:.1f} W")

# 讀取溫度
temp = pynvml.nvmlDeviceGetTemperature(handle, pynvml.NVML_TEMPERATURE_GPU)
print(f"GPU Temp: {temp}°C")

pynvml.nvmlShutdown()
```

## 功耗 Benchmark 最佳實踐

### 環境準備

```bash
#!/bin/bash
# prepare_power_benchmark.sh

# 1. 設定 performance governor
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# 2. 停用 turbo boost（可選，為了穩定性）
echo 1 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo

# 3. 確保冷卻充足
# （等待溫度穩定）

# 4. 停用不必要的服務
sudo systemctl stop cron
sudo systemctl stop unattended-upgrades
```

### 測量流程

```text
功耗測量流程：

1. 預熱
   - 執行 benchmark 直到溫度穩定
   - 通常需要 1-5 分鐘

2. 基準測量
   - 測量 idle 功耗
   - 作為基準線

3. 負載測量
   - 執行 benchmark
   - 同時記錄功耗

4. 多次重複
   - 至少 3-5 次
   - 計算平均值和標準差
```

## Summary

功耗效能分析的關鍵要點：

### 測量工具

- **RAPL**: Intel CPU 功耗
- **nvidia-smi**: NVIDIA GPU 功耗
- **sensors**: 溫度監控

### 關鍵指標

- **GFLOPS/W**: 效能功耗比
- **Energy**: 總能量消耗
- **Thermal headroom**: 溫度餘裕

### 影響因素

- 頻率和電壓
- 熱節流
- 工作負載特性

### 最佳實踐

- 固定頻率測試
- 等待溫度穩定
- 多次測量取統計值
- 記錄環境條件
