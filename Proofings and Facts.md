
---
2026-06-09 12:29 
Node : [[The Memory Wall]]
Sub-Node : 

---
**Latency** — how long it takes to _get_ one piece of data. You ask for a value from RAM, how many nanoseconds before it arrives. Like the delay between ordering food and it reaching your table.

**Bandwidth** — how much data you can move _per second_ once it's flowing. Like how many dishes the kitchen can send out per minute once they're cooking.

## Claude responded: Latency — how long it takes to get one piece of data.

**Latency** — how long it takes to _get_ one piece of data. You ask for a value from RAM, how many nanoseconds before it arrives. Like the delay between ordering food and it reaching your table.

**Bandwidth** — how much data you can move _per second_ once it's flowing. Like how many dishes the kitchen can send out per minute once they're cooking.

#### Latency-Bandwidth Disparity
This effect is vividly underscored by empirical data: from 1997 to 2009, [RAM](https://www.emergentmind.com/topics/reconstruction-anchored-diffusion-model-ram) capacity increased ≈250× while its speed only improved ≈25× ([Douglas, 2011](https://www.emergentmind.com/papers/1105.1815)). The system thus becomes latency-bound even if bandwidth and capacity are abundant.

Notably, server-grade compute FLOPS have grown ≈3.0× every two years, whereas DRAM bandwidth and interconnect bandwidth have grown only ≈1.6× and 1.4× every two years, respectively. This creates a memory–compute ratio that accelerates exponentially, adversely affecting attainable performance for workloads with low arithmetic intensity

#### Parallel and Multicore Architectures
- **Shared-memory contention**: Increasing core count elevates the rate of concurrent memory requests, and when the aggregate surpasses memory subsystem capacity, average latency per access increases markedly (M/M/1 queuing effect)
- **CPU-memory frequency ratio**: As CPU clock rate (FCPUFCPU​) outpaces DRAM (FMEMFMEM​), each DRAM access costs more CPU cycles (ρ=1+kϕρ=1+kϕ), further amplifying the effective wall

While system designers historically emphasized memory bandwidth, evidence indicates that for most modern workloads—especially with DRAM and emerging non-volatile storage—access latency predominates

####  Methodological and Architectural Attacks on the Memory Wall

Several methodologies have emerged to mitigate the memory wall:

- **User-Mode Page Management**: By virtualizing [MMU](https://www.emergentmind.com/topics/minimal-motion-unlearning-mmu) page tables in user space, bypassing kernel page-fault traps, memory allocation and resizing exhibit 10× and 4.5× speedups, respectively, with up to 2× improvement in whole-application latency ([Douglas, 2011](https://www.emergentmind.com/papers/1105.1815)). This approach enables near-O(1) scaling with allocation size.
- **Parallel Speedup Models**: Formal variable-delay speedup models incorporating memory latency and frequency ratios improve predictivity and guide off-line/on-line scheduling ([Furtunato et al., 2019](https://www.emergentmind.com/papers/1905.01234)).
- **Memory Compression**: Inserting an adaptive numeric encoder between memory and computation (e.g., APAX), compressing operands by 3×–10×, boosts effective bandwidth and reduces time to result by 1.8×–3× on real workloads, with negligible correlation loss ([Wegener, 2013](https://www.emergentmind.com/papers/1303.4994)).
- **[Processing-in-Memory](https://www.emergentmind.com/topics/processing-in-memory-pim) ([PIM](https://www.emergentmind.com/topics/processing-in-memory-pim-devices)) and Crossbar Partitioning**: Processing logic near or inside memory arrays (e.g., memristive crossbars in PartitionPIM) enables massive parallelism and greatly increased throughput, up to 11× for 32-way partitioned multiplication and 14× for sorting, with area and power overheads kept near optimal via novel peripheral circuit design ([Leitersdorf et al., 2022](https://www.emergentmind.com/papers/2206.04200)).
- **[3D](https://www.emergentmind.com/topics/transformer-based-flowm-3d) Near-Memory Compute and Stacking**: Sunrise AI chips leverage sub-micron [hybrid](https://www.emergentmind.com/topics/hg-tnet-hybrid) bonding of DRAM logic, providing 7× bandwidth and 20× capacity improvement over state-of-the-art, removing cross-chip and external interconnect as bottlenecks ([Tam et al., 2020](https://www.emergentmind.com/papers/2009.13664)).
- **Direct Accelerator-driven IO Architectures**: The Erudite architecture couples programmable accelerators to high-density local storage, enabling thousands of in-flight memory requests to hide latency, and scales bandwidth/compute linearly, removing reuse bottlenecks ([Qureshi et al., 2020](https://www.emergentmind.com/papers/2008.10169)).
- **System-level Offload and State Partitioning (ZeRO-Infinity)**: For extreme-scale deep learning, model state is partitioned and offloaded between HBM, CPU DRAM, and NVMe, allowing >50× larger models per node than classic schemes. Prefetch/overlap logic, bandwidth-centric partitioning, and activation checkpointing permit efficient operation even when models far exceed GPU capacity ([Rajbhandari et al., 2021](https://www.emergentmind.com/papers/2104.07857)).