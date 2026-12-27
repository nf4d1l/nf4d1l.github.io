---
title: GPU kernel optimization
area: SYS
description: Compiler-level layout selection, performance measurement, and hardware-aware scientific computing.
status: Accepted poster · TritonNext 2027
order: 3
tags:
- gpu
- systems
---

On NVIDIA L4, hardware-aware layout selection improved 16 of 17 gather-reduction cases over stock Triton, with a geometric mean speedup of **1.469×**. The best measured choice per case yielded 1.494×.

Loop-nested kernels behaved differently. Seven of 16 cases regressed, and the geometric mean speedup was 0.976×. This led me to test whether moving a conversion outside the loop helps across different GPU architectures.

[Read the LACE v2 follow-up on MI300X and L4](/projects/lace-v2/)
