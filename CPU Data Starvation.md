
---
2026-06-09 12:09 
Node : [[The Memory Wall]]
Sub-Node : 

--- 
 In ***temporal locality***, the target dataset is reused several times over a short period. The first time the dataset is accessed, the system must bring it to cache from slow memory; the next time, however, the processor will fetch it directly (and much more quickly) from the cache. 
 
 In ***spatial locality***, the dataset is accessed sequentially from memory. In this case, circuits are designed to fetch memory elements that are clumped together much faster than if they’re dispersed. In addition, specialized circuitry (even in current commodity hardware) offers [[Prefetching]] ,that is, it can look at memory-access patterns and predict when a certain chunk of data will be used and start to transfer it to cache before the CPU has actually asked for it. The net result is that the CPU can retrieve data much faster when spatial locality is properly used.