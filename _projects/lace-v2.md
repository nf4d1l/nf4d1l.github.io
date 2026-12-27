---
title: "LACE v2.0 on AMD MI300X and NVIDIA L4"
area: SYS
description: Does moving a tensor layout conversion outside a loop help on both GPUs?
status: Cross-vendor experiments completed · December 2026
order: -1
tags: [gpu, systems, triton, scientific-computing]
---

I extended the [NVIDIA L4 study](/projects/gpu-kernels/) with AMD Instinct MI300X measurements. LACE v2 models the portion of conversion latency that other work cannot hide. I tested the motivation for that model by changing where Triton kernels convert data between layouts.

## Moving the conversion outside the loop

Across 16 nested-transpose configurations, the geometric mean speedup over stock Triton was **1.040× on MI300X** and **0.976× on L4**. The exploratory workload bootstrap interval for MI300X was 0.986–1.100×, which includes parity.

## Why the memory access pattern mattered

In a separate test with 16 controlled configurations, I divided the runtime with a conversion inside the loop by the runtime with it moved outside. Values above one favor moving the conversion.

| GPU | Cached | Streaming |
|---|---:|---:|
| AMD MI300X | 1.471× | 0.898× |
| NVIDIA L4 | 1.015× | 1.000× |

On MI300X the faster placement reversed between regimes. On L4 the two placements were close. These ratios compare placements on each device, not absolute speeds across GPUs.

## Limits of the evidence

The archived AMD gather-reduction data cover only a smoke test. The placement results do not establish that the prototype selector outperforms stock Triton on held-out workloads.
