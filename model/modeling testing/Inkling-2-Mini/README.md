# Inkling 2 Mini — benchmark evidence

This directory records publicly reported benchmark results for **Inkling 2 Mini** without presenting them as local RTX 5070 measurements.

## Model and hardware facts

- Model: `thinkingmachines/Inkling-2-Mini`
- 26.4B total parameters; 3.4B active parameters; approximately 5.4B effective active parameters per token with looping.
- Native checkpoint: approximately 20 GB, mixed NVFP4 and MXFP8.
- The comparison target is an RTX 5070 with 12 GB VRAM. No local run on that GPU is represented in these files. Full native checkpoint residency exceeds the card's VRAM; offloading/quantization changes the runtime setup and must be measured separately.

## Publicly reported results

| Benchmark | Score | Provenance |
|---|---:|---|
| SWE-bench Verified | 79.2% | Publisher-reported; bash only |
| Terminal-Bench 2.1 | 71.6% | Publisher-reported; pi v0.83.0 |
| SWE-bench Pro v2 (Hard) | 77.9% | Publisher-reported; mini-swe-agent v2.4.6; 51 tasks |
| HumanEval | Not reported | No matching publisher result found |
| MBPP | Not reported | No matching publisher result found |
| SWE-ReBench | Not reported | No matching publisher result found |
| Original SWE-bench Pro | Not reported | Do not substitute Pro v2 Hard |

## Data rules

- `publisher_reported` means the value is copied from the publisher's evaluation table; it is not an independent replication.
- `not_reported` uses JSON `null`, not zero and not an invented estimate.
- The additional `SWE-bench-Pro-v2-Hard.json` keeps the Pro v2 Hard result separate from original SWE-bench Pro.
- `target_hardware_measurement_status` is `not_run`. No target-GPU score, throughput, latency, VRAM peak, or quantization-specific result is claimed.
- No synthetic task-level rows are generated for this model. The existing four-model synthetic fixtures elsewhere in the repository remain unchanged and must continue to be identified as synthetic.

## Sources

- Publisher announcement: https://thinkingmachines.ai/news/inkling-2-mini/
- Publisher model card and evaluation table: https://huggingface.co/thinkingmachines/Inkling-2-Mini

Last evidence review: 2026-12-10.
