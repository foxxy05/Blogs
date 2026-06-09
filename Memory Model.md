
---
2026-06-09 11:17 
Node : [[The Memory Wall]]
Sub-Node : [[CPU Data Starvation]] 
				[[Evolution of hiearchical memory model.png]]   
				[[Memory wall graph.jpg]]
				[[dPnaH-the-memory-wall-.png\]]
				 

--- 
```
// memory access computation (14ms)
#pragma omp parallel for reduction (+:sum)
for(int i = 0; i < N; i++){
	sum += udata[i];
}
```

```
// direct CPU Computation (3.5ms)
#pragma omp parallel for reduction (+:sum)
for(int i = 0; i < N; i++){
	sum += (float)i;
}
```


One might think initially that the CPU is at its peak performance in both the cases, which is true to an extent but clearly, computing directly in the CPU is almost 4X faster than via access memory. 

So if the CPU can indeed perform the same task faster, and almost 4X faster, in one case than another then surely the issue is not with the computation speed of the CPU. Lets take a brief look at what goes behind the this. 


- History of CPU vs Memory Speeds
- Evolution of hierarchical memory
- Compression and Data Access
- Multicore Age
	- NUMA
	- CUDA
	- OPENCL


Data embedding
```
<iframe title="The Memory Wall" aria-label="Line chart" id="datawrapper-chart-dPnaH" src="https://datawrapper.dwcdn.net/dPnaH/1/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="456" data-external="1"></iframe><script type="text/javascript">(function(){function e(){window.addEventListener(`message`,function(e){if(e.data[`datawrapper-height`]!==void 0){var t=document.querySelectorAll(`iframe`);for(var n in e.data[`datawrapper-height`])for(var r=0,i;i=t[r];r++)if(i.contentWindow===e.source){var a=e.data[`datawrapper-height`][n]+`px`;i.style.height=a}}})}e()})();</script>
```