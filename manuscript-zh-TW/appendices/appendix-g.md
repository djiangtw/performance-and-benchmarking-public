# 附錄 G：延伸閱讀

---

> "Standing on the shoulders of giants."

這個附錄提供 performance engineering、benchmarking 和 optimization 的精選資源。

## 本書閱讀指引（Reading Guide）

### 依讀者類型的閱讀路徑

不同讀者可以用不同路徑閱讀本書。以下只是建議起點，而不是嚴格順序。

| 讀者類型               | 目標                         | 建議章節（主體內容）                          |
|------------------------|------------------------------|----------------------------------------------|
| 系統／嵌入式工程師     | 理解系統瓶頸與量測方法       | Ch 1–4, 5–8, 9, 16–18, 19–22, 30, 33–35       |
| ML／AI 工程師         | 聚焦 AI/ML 與 LLM 效能       | Ch 1–4, 5, 8, 19, 20, 23–27, 30, 32–35        |
| HPC／效能研究導向讀者 | 結合理論、硬體與模型         | Ch 1–4, 5–7, 10–12, 16–18, 23–27, 30–32, 33–35 |

閱讀過程中，當你想實作或動手實驗，可以再搭配附錄中的 hands-on 練習與環境設定說明。

### 主題索引（Concept → Chapters）

當你只記得「概念」但忘了章節編號時，可以用這個主題索引快速回到本書對應位置。

- **Benchmarking methodology／統計觀念**：Ch 1–4, 10
- **Profiling tools／觀測工具**：Ch 5–8, 30–32
- **Cache／記憶體與 locality**：Ch 2, 6, 12–15, 18，附錄 C、附錄 E
- **資料結構與演算法在實務中的效能**：Ch 13–15, 30, 31
- **平行化與 multi-core scaling**：Ch 16–18, 23, 30–32
- **Embedded／footprint 限制**：Ch 9, 19–22，附錄 B、附錄 E
- **AI／ML 與 LLM 效能**：Ch 20, 23–27, 29, 32
- **端到端實務（如何 benchmark／optimize／導入 CI/CD）**：Ch 33–35，附錄 A

未來如果章節結構有調整，優先更新這個主題索引即可，無需在每一章加入大量 cross-links。

## Books

### Systems Background

**Computer Systems: A Programmer's Perspective** (3rd Edition)
*Randal E. Bryant and David R. O'Hallaron*
Pearson, 2015

現代電腦系統的整體導論，從程式設計師角度解釋 CPU、memory、I/O、network 等組成。作為本書的「系統背景補強」非常合適。

### Performance Engineering

**Systems Performance: Enterprise and the Cloud** (2nd Edition)
*Brendan Gregg*
Addison-Wesley, 2020

Performance analysis 的聖經。涵蓋 methodology、profiling tools 和真實 case studies。

**重點章節**：

- Chapter 2: Methodologies
- Chapter 6: CPUs
- Chapter 7: Memory
- Chapter 13: perf

---

**BPF Performance Tools**
*Brendan Gregg*
Addison-Wesley, 2019

Linux performance observability 的現代工具。深入 eBPF 和 tracing。

**重點章節**：

- Chapter 4: BCC
- Chapter 5: bpftrace
- Chapter 6-15: 各子系統分析

---

**The Art of Writing Efficient Programs**
*Fedor G. Pikus*
Packt Publishing, 2021

C++ 高效能程式設計實戰指南。

**重點章節**：

- Chapter 2: Performance Measurements
- Chapter 3: CPU Architecture
- Chapter 4: Memory Architecture
- Chapter 9: High-Performance C++

---

### Computer Architecture

**Computer Architecture: A Quantitative Approach** (6th Edition)
*John L. Hennessy and David A. Patterson*
Morgan Kaufmann, 2017

處理器架構的權威參考。

**重點章節**：

- Chapter 1: Fundamentals
- Chapter 2: Memory Hierarchy
- Appendix A: Instruction Set Principles

---

**Modern Processor Design**
*John Paul Shen and Mikko H. Lipasti*
Waveland Press, 2013

深入 superscalar processors 和 out-of-order execution。

---

### Benchmarking

**Performance Solutions: A Practical Guide**
*Connie U. Smith and Lloyd G. Williams*
Addison-Wesley, 2001

Software performance engineering 的經典著作。

---

**Every Computer Performance Book**
*Bob Wescott*
CreateSpace, 2013

Performance analysis 的實用入門書。

---

## Papers

### Benchmarking Methodology

**How Not to Measure Computer System Performance**
*David J. Lilja*
IEEE Computer, 2005

常見 benchmarking 錯誤的經典分析。

---

**Producing Wrong Data Without Doing Anything Obviously Wrong!**
*Todd Mytkowicz et al.*
ASPLOS, 2009

展示環境變數如何影響 benchmark 結果。

**關鍵發現**：

- UNIX environment size affects performance
- Link order matters
- Measurement bias is pervasive

---

**Rigorous Benchmarking in Reasonable Time**
*Tomas Kalibera and Richard Jones*
ISMM, 2013

統計方法應用於 benchmarking。

---

**Stabilizer: Statistically Sound Performance Evaluation**
*Charlie Curtsinger and Emery D. Berger*
ASPLOS, 2013

透過隨機化 techniques，讓 performance 測量對 noise 更穩健、統計上更可靠。

---

### Roofline Model

**Roofline: An Insightful Visual Performance Model**
*Samuel Williams et al.*
Communications of the ACM, 2009

Roofline model 的原始論文。

---

**Cache-aware Roofline Model**
*Aleksandar Ilic et al.*
IEEE TPDS, 2017

擴展 Roofline 到多層 cache。

---

### AI/ML Benchmarks

**MLPerf: An Industry Standard Benchmark Suite**
*Peter Mattson et al.*
IEEE Micro, 2020

MLPerf benchmark suite 的設計原理。

---

**Measuring the Algorithmic Efficiency of Neural Networks**
*Danny Hernandez and Tom Brown*
arXiv, 2020

AI 效率趨勢分析。

---

## Online Resources

### Optimization Manuals

**Agner Fog's Optimization Resources**
<https://www.agner.org/optimize/>

x86/x64 optimization 的最全面資源：

- Optimizing software in C++
- Instruction tables
- Microarchitecture analysis

---

**Intel 64 and IA-32 Architectures Optimization Reference Manual**
<https://software.intel.com/content/www/us/en/develop/articles/intel-sdm.html>

Intel 處理器的官方 optimization guide。

---

**ARM Performance Analysis Guides**
<https://developer.arm.com/documentation/>

ARM 處理器的效能分析文檔。

---

### Memory & Cache

**What Every Programmer Should Know About Memory**
*Ulrich Drepper*
<https://people.freebsd.org/~lstewart/articles/cpumemory.pdf>

Memory hierarchies 的經典長文（114 頁）。

---

**Gallery of Processor Cache Effects**
*Igor Ostrovsky*
<http://igoro.com/archive/gallery-of-processor-cache-effects/>

Cache effects 的互動式展示。

---

### Benchmarking Tools

**SPEC CPU 2017**
<https://www.spec.org/cpu2017/>

工業標準 CPU benchmarks。

---

**Phoronix Test Suite**
<https://www.phoronix-test-suite.com/>

Linux 上最大的 benchmark 集合。

---

**Google Benchmark**
<https://github.com/google/benchmark>

C++ microbenchmarking library。

---

## Courses

**MIT 6.172: Performance Engineering of Software Systems**
<https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/>

MIT 的 performance engineering 課程。涵蓋 profiling、cache optimization、parallelism。

---

**Berkeley CS267: Applications of Parallel Computers**
<https://sites.google.com/lbl.gov/cs267-spr2024>

HPC 和 parallel computing 的進階課程。

---

**CMU 15-418/618: Parallel Computer Architecture and Programming**
<http://www.cs.cmu.edu/~418/>

Parallel programming 的經典課程。

---

## Blogs

**Brendan Gregg's Blog**
<https://www.brendangregg.com/>

Performance analysis 大師的部落格。必讀文章：

- Linux Performance (overview)
- Flame Graphs
- CPU Flame Graphs

---

**Mechanical Sympathy**
<https://mechanical-sympathy.blogspot.com/>

Hardware-aware programming 的深度討論。

---

**Daniel Lemire's Blog**
<https://lemire.me/blog/>

Data-oriented design 和 SIMD optimization。

---

**Travis Downs' Blog**
<https://travisdowns.github.io/>

低階 CPU performance 分析。

---

## Tools

### Profiling

| Tool | Platform | Description |
|------|----------|-------------|
| perf | Linux | Linux 內建 profiler |
| VTune | x86 | Intel 的進階 profiler |
| Instruments | macOS | Apple 的 profiling suite |
| Tracy | Cross | Game development profiler |

### Benchmarking

| Tool | Language | Description |
|------|----------|-------------|
| Google Benchmark | C++ | Microbenchmark library |
| Criterion | Rust | Rust benchmark library |
| pytest-benchmark | Python | Python benchmark plugin |
| JMH | Java | Java microbenchmark harness |

### Visualization

| Tool | Description |
|------|-------------|
| FlameGraph | Stack trace visualization |
| Perfetto | Chrome trace viewer |
| Hotspot | perf data visualization |

---

## Summary

**學習路徑建議（依讀者類型）**：

| 讀者類型 | 核心書籍 | 關鍵論文／資源 | 建議課程 |
|----------|----------|----------------|----------|
| 系統／嵌入式工程師 | *Systems Performance* | Drepper「What Every Programmer Should Know About Memory」 | MIT 6.172 |
| ML 工程師 | *Systems Performance* | MLPerf 論文；Algorithmic Efficiency 論文 | CS267（選讀） |
| HPC／研究者 | *Computer Architecture: A Quantitative Approach* | Roofline＋Cache-aware Roofline | CS267 或 15-418/618 |

### 系統／嵌入式工程師

- 先讀 *Systems Performance*，建立 methodology 和工具觀念。
- 需要硬體直覺時，用 CAQA Chapter 1–2 ＋ Roofline 論文當作 mental model。
- 遇到奇怪的 cache／latency 行為時，回來查 Drepper 的 Memory 論文與 Agner Fog manuals。

### ML 工程師

- 搭配本書 AI/ML 相關章節，一起閱讀 MLPerf 論文與 Algorithmic Efficiency 論文。
- 用 *Systems Performance* 建立整體系統瓶頸與量測流程的觀念。
- 參考 Berkeley CS267 中與 dense linear algebra／GPU 相關的講義。

### HPC／研究導向讀者

- 以 CAQA＋Modern Processor Design 建立架構底層知識。
- 系統性閱讀 Roofline 與 Cache-aware Roofline 論文，實際套用到自己的 kernels。
- 以 CS267 或 CMU 15-418/618 作為 parallel architecture 與 performance case study 的固定課程路線。

**持續追蹤**：

- Brendan Gregg's blog（Linux performance 實戰）
- Daniel Lemire's blog（SIMD & data optimization）
- MLPerf results（AI benchmark 趨勢）

---
