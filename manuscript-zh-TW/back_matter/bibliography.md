# 參考文獻

本參考文獻列出本書引用的關鍵資源，按類別組織。

---

## 書籍

### Computer Architecture

**Computer Architecture: A Quantitative Approach (6th Edition)**
*John L. Hennessy and David A. Patterson*
Morgan Kaufmann, 2017
Computer architecture 的權威參考，涵蓋 memory hierarchy、cache design 和 performance analysis。

**Modern Processor Design: Fundamentals of Superscalar Processors**
*John Paul Shen and Mikko H. Lipasti*
Waveland Press, 2013
現代 processor microarchitecture 的全面涵蓋，包括 cache design 和 memory systems。

### Performance Optimization

**Systems Performance: Enterprise and the Cloud (2nd Edition)**
*Brendan Gregg*
Addison-Wesley, 2020
Performance analysis 和 optimization 的全面指南，涵蓋 profiling tools 和 methodologies。

**The Art of Writing Efficient Programs**
*Fedor G. Pikus*
Packt Publishing, 2021
撰寫高效能程式的實用指南，廣泛涵蓋 cache optimization。

**Optimization Manuals**
*Agner Fog*
<https://agner.org/optimize/>
持續更新的 x86 optimization、microarchitecture 和 SIMD programming 資源。

---

## 重要論文

### Benchmarking Methodology

**"Producing Wrong Data Without Doing Anything Obviously Wrong!"**
*Todd Mytkowicz, Amer Diwan, Matthias Hauswirth, Peter F. Sweeney*
ASPLOS '09, 2009
理解 benchmarking 中的測量陷阱和偏差的必讀論文。

**"Stabilizer: Statistically Sound Performance Evaluation"**
*Charlie Curtsinger and Emery D. Berger*
ASPLOS '13, 2013
Sound performance evaluation 的 randomization 技術。

### Memory Systems

**"What Every Programmer Should Know About Memory"**
*Ulrich Drepper*
2007
<https://www.akkadia.org/drepper/cpumemory.pdf>
Memory hierarchy、cache behavior 和 DRAM systems 的全面指南。

### Performance Modeling

**"Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities"**
*Gene M. Amdahl*
AFIPS Spring Joint Computer Conference, 1967, pp. 483-485
Amdahl's Law 的原始論文。論證工作負載的串行部分從根本上限制了並行加速。
<https://dl.acm.org/doi/10.1145/1465482.1465560>

**"Reevaluating Amdahl's Law"**
*John L. Gustafson*
Communications of the ACM, Vol. 31, No. 5, May 1988, pp. 532-533
提出 scaled speedup 作為替代視角：隨著資源增加，問題規模可以按比例增長。
<https://doi.org/10.1145/42411.42415>

**"A Simple Capacity Model of Massively Parallel Transaction Systems"**
*Neil J. Gunther*
CMG Conference, 1993
Universal Scalability Law (USL) 的原始論文，擴展 Amdahl's Law 以包含 coherence overhead。
<http://www.perfdynamics.com/Manifesto/USLscalability.pdf>

**"Roofline: An Insightful Visual Performance Model for Multicore Architectures"**
*Samuel Williams, Andrew Waterman, David Patterson*
Communications of the ACM, Vol. 52, No. 4, April 2009, pp. 65-76
Roofline model 的基礎論文。
<https://doi.org/10.1145/1498765.1498785>

**"A Proof for the Queuing Formula: L = λW"**
*John D. C. Little*
Operations Research, Vol. 9, No. 3, 1961, pp. 383-387
Little's Law 的嚴謹證明，建立穩態排隊系統的基本關係 L = λW。
<https://doi.org/10.1287/opre.9.3.383>

**"Stochastic Processes Occurring in the Theory of Queues and Their Analysis by the Method of the Imbedded Markov Chain"**
*David G. Kendall*
The Annals of Mathematical Statistics, Vol. 24, No. 3, 1953, pp. 338-354
引入 Kendall 記號 (A/S/c) 分類排隊系統，至今仍是標準記號。
<https://www.jstor.org/stable/2236285>

### AI/ML Benchmarking

**"MLPerf Training Benchmark"**
*Peter Mattson et al.*
MLSys '20, 2020
ML training performance 的業界標準 benchmark。

---

## 工具和 Benchmarks

### CPU Benchmarks

**CoreMark** - EEMBC
<https://www.eembc.org/coremark/>
業界標準的 embedded CPU benchmark。

**SPEC CPU** - Standard Performance Evaluation Corporation
<https://www.spec.org/cpu/>
全面的 CPU benchmark suite。

### Memory Benchmarks

**STREAM Benchmark** - John D. McCalpin
<https://www.cs.virginia.edu/stream/>
Memory bandwidth 測量 benchmark。

**LMbench** - Larry McVoy and Carl Staelin
<https://lmbench.sourceforge.net/>
Memory latency 和 system call benchmarks。

### Profiling Tools

**Linux perf**
<https://perf.wiki.kernel.org/>
Hardware performance counter access 和 profiling。

**Flame Graphs** - Brendan Gregg
<https://www.brendangregg.com/flamegraphs.html>
Profiling data 的視覺化技術。

### AI/ML Benchmarks

**MLPerf** - ML Commons
<https://mlcommons.org/>
AI/ML benchmarks 的業界聯盟。

---

## 線上資源

**Brendan Gregg's Blog**
<https://brendangregg.com/>
Performance analysis 技術和工具的重要資源。

**Compiler Explorer (Godbolt)**
<https://godbolt.org/>
探索 compiler output 的線上工具。

**Quick Bench**
<https://quick-bench.com/>
線上 C++ microbenchmarking 工具。

---

## 作者的其他作品

**Data Structures in Practice: A Hardware-Aware Approach**
*Danny Jiang*, 2025
涵蓋 cache-conscious data structures 和 benchmarking methodology。

**See RISC-V Run: Fundamentals**
*Danny Jiang*, 2025
RISC-V architecture 和 system software 的全面指南。

---

## 參考說明

所有 URLs 於 2026 年 1 月驗證。由於線上資源的性質，某些連結可能隨時間變更。如需更新連結和勘誤，請訪問本書的 repository。

---

**最後更新**: January 2026

