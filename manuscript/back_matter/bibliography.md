# Bibliography and References

This bibliography lists the key resources referenced throughout the book, organized by category.

---

## Books

### Computer Architecture

**Computer Architecture: A Quantitative Approach (6th Edition)**
*John L. Hennessy and David A. Patterson*
Morgan Kaufmann, 2017
The definitive reference on computer architecture, covering memory hierarchy, cache design, and performance analysis.

**Modern Processor Design: Fundamentals of Superscalar Processors**
*John Paul Shen and Mikko H. Lipasti*
Waveland Press, 2013
Comprehensive coverage of modern processor microarchitecture, including cache design and memory systems.

### Performance Optimization

**Systems Performance: Enterprise and the Cloud (2nd Edition)**
*Brendan Gregg*
Addison-Wesley, 2020
The definitive guide to systems performance analysis and optimization. Covers profiling tools, tracing, and methodologies.

**The Art of Writing Efficient Programs**
*Fedor G. Pikus*
Packt, 2021
Modern C++ performance optimization techniques with practical examples.

**Optimization Manuals**
*Agner Fog*
<https://agner.org/optimize/>
Continuously updated resource on x86 optimization, microarchitecture, and SIMD programming.

---

## Academic Papers

### Benchmarking Methodology

**"Producing Wrong Data Without Doing Anything Obviously Wrong!"**
*Todd Mytkowicz, Amer Diwan, Matthias Hauswirth, Peter F. Sweeney*
ASPLOS '09, 2009
Essential reading for understanding measurement pitfalls and bias in benchmarking.

**"Stabilizer: Statistically Sound Performance Evaluation"**
*Charlie Curtsinger and Emery D. Berger*
ASPLOS '13, 2013
Addresses randomization techniques for sound performance evaluation.

**"Statistically Rigorous Java Performance Evaluation"**
*Andy Georges, Dries Buytaert, Lieven Eeckhout*
OOPSLA '07, 2007
Statistical methods for reliable performance measurement.

### Memory Systems

**"What Every Programmer Should Know About Memory"**
*Ulrich Drepper*
2007
<https://www.akkadia.org/drepper/cpumemory.pdf>
Comprehensive guide to memory hierarchy, cache behavior, and DRAM systems.

**"Cache-Conscious Structure Layout"**
*Trishul M. Chilimbi, Bob Davidson, James R. Larus*
PLDI '99, 1999
Foundational work on cache-aware data structure design.

### Performance Modeling

**"Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities"**
*Gene M. Amdahl*
AFIPS Spring Joint Computer Conference, 1967, pp. 483-485
The original paper introducing what became known as Amdahl's Law. Argues that the serial portion of a workload fundamentally limits parallel speedup.
<https://dl.acm.org/doi/10.1145/1465482.1465560>

**"Reevaluating Amdahl's Law"**
*John L. Gustafson*
Communications of the ACM, Vol. 31, No. 5, May 1988, pp. 532-533
Proposes scaled speedup as an alternative perspective: as resources increase, problem size can grow proportionally.
<https://doi.org/10.1145/42411.42415>

**"A Simple Capacity Model of Massively Parallel Transaction Systems"**
*Neil J. Gunther*
CMG Conference, 1993
The original paper introducing the Universal Scalability Law (USL), which extends Amdahl's Law to include coherence overhead.
<http://www.perfdynamics.com/Manifesto/USLscalability.pdf>

**"Roofline: An Insightful Visual Performance Model for Multicore Architectures"**
*Samuel Williams, Andrew Waterman, David Patterson*
Communications of the ACM, Vol. 52, No. 4, April 2009, pp. 65-76
The foundational paper on the Roofline model for performance analysis.
<https://doi.org/10.1145/1498765.1498785>

**"A Proof for the Queuing Formula: L = λW"**
*John D. C. Little*
Operations Research, Vol. 9, No. 3, 1961, pp. 383-387
The rigorous proof of Little's Law, establishing the fundamental relationship L = λW for stable queuing systems.
<https://doi.org/10.1287/opre.9.3.383>

**"Stochastic Processes Occurring in the Theory of Queues and Their Analysis by the Method of the Imbedded Markov Chain"**
*David G. Kendall*
The Annals of Mathematical Statistics, Vol. 24, No. 3, 1953, pp. 338-354
Introduces Kendall's notation (A/S/c) for classifying queuing systems, which remains the standard notation today.
<https://www.jstor.org/stable/2236285>

### AI/ML Benchmarking

**"MLPerf Training Benchmark"**
*Peter Mattson et al.*
MLSys '20, 2020
Industry-standard benchmark for ML training performance.

**"MLPerf Inference Benchmark"**
*Vijay Janapa Reddi et al.*
ISCA '20, 2020
Industry-standard benchmark for ML inference performance.

---

## Tools and Benchmarks

### CPU Benchmarks

**CoreMark** - EEMBC
<https://www.eembc.org/coremark/>
Industry-standard embedded CPU benchmark.

**SPEC CPU** - Standard Performance Evaluation Corporation
<https://www.spec.org/cpu/>
Comprehensive CPU benchmark suite.

### Memory Benchmarks

**STREAM Benchmark** - John D. McCalpin
<https://www.cs.virginia.edu/stream/>
Memory bandwidth measurement benchmark.

**LMbench** - Larry McVoy and Carl Staelin
<https://lmbench.sourceforge.net/>
Memory latency and system call benchmarks.

### Storage Benchmarks

**Flexible I/O Tester (fio)**
<https://github.com/axboe/fio>
Comprehensive storage I/O benchmarking tool.

### Profiling Tools

**Linux perf**
<https://perf.wiki.kernel.org/>
Hardware performance counter access and profiling.

**Flame Graphs** - Brendan Gregg
<https://www.brendangregg.com/flamegraphs.html>
Visualization technique for profiling data.

### AI/ML Benchmarks

**MLPerf** - ML Commons
<https://mlcommons.org/>
Industry consortium for AI/ML benchmarks.

---

## Online Resources

**Brendan Gregg's Blog**
<https://brendangregg.com/>
Essential resource for performance analysis techniques and tools.

**Compiler Explorer (Godbolt)**
<https://godbolt.org/>
Online tool for exploring compiler output.

**Quick Bench**
<https://quick-bench.com/>
Online C++ microbenchmarking tool.

---

## Related Books by the Author

**Data Structures in Practice: A Hardware-Aware Approach**
*Danny Jiang*, 2025
Covers cache-conscious data structures and benchmarking methodology.

**See RISC-V Run: Fundamentals**
*Danny Jiang*, 2025
Comprehensive guide to RISC-V architecture and system software.

---

## Note on References

All URLs were verified as of January 2026. Due to the nature of online resources, some links may change over time. For updated links and errata, please visit the book's repository.

For detailed metadata on all references, see `docs/core/metadata.yaml`.

---

**Last Updated**: January 2026
