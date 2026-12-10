# Inkling 2 Mini — Coding Benchmark Evaluation

## Model profile

| Property | Published specification |
|---|---|
| Model ID | `thinkingmachines/Inkling-2-Mini` |
| Provider | Thinking Machines Lab, Inc. |
| Release | 20 November 2026 |
| Architecture | 24-layer looped transformer with sparse Mixture-of-Experts layers |
| Parameters | 26.4B total; 5.4B active with three loop passes |
| Single-pass active parameters | 3.4B |
| Expert routing | 8 of 128 experts per token |
| Native numerical formats | NVFP4 and MXFP8 |
| Native checkpoint size | Approximately 20 GB |
| Recommended VRAM | 32 GB or more |
| Hardware comparison target | NVIDIA RTX 5070 12 GB |

Source: [Thinking Machines Lab model card](https://thinkingmachines.ai/model-card/inkling-2-mini/).

## Coding evaluation results

| Benchmark | Version | Score | Published harness | Dataset ID | Evaluation task ID |
|---|---|---:|---|---|---|
| SWE-bench Verified | Verified | 79.2% | Bash-only scaffold | `SWE-bench/SWE-bench_Verified` | `swe_bench_%_resolved` |
| Terminal-Bench | 2.1 | 71.6% | pi v0.83.0 | `harborframework/terminal-bench-2.1` | `terminalbench_2_1` |
| SWE-bench Pro | v2 (Hard) | 77.9% | mini-swe-agent v2.4.6 | `ScaleAI/SWE-bench_Pro` | `SWE_Bench_Pro_hard` |
| DeepSWE | v1.1 | 48.2% | mini-swe-agent v2.4.6 | `datacurve/deep-swe` | `deep_swe` |
| Terminal-Bench | 4.0 | 5.6% | mini-swe-agent v2.4.6 | `harborframework/terminal-bench` | `terminalbench_4` |
| SWE-bench Multilingual | — | 73.7% | Bash-only scaffold | `SWE-bench/SWE-bench_Multilingual` | `swe_bench_multilingual_%_resolved` |

The dataset IDs and task IDs are taken from the model's public Hugging Face evaluation metadata. They identify the registered benchmark and task definition, not a private benchmark execution ID.

## Benchmark metadata record

- Model evaluation registry: [Hugging Face evaluation file](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/.eval_results/Inkling-2-Mini.yaml)
- Registry revision: `eab2fa4579f97e9800ea81c9ff469b129a1bc046`
- Registry record: [commit eab2fa4](https://huggingface.co/thinkingmachines/Inkling-2-Mini/commit/eab2fa4579f97e9800ea81c9ff469b129a1bc046)
- Registry entry date: 23 November 2026
- Execution run ID: not present in the public registry record
- Local RTX 5070 reproduction: not performed

## Additional benchmark slots

HumanEval, MBPP, SWE-ReBench, and original SWE-bench Pro do not have matching results in this publisher evaluation registry. Their values are stored as JSON `null`; no estimate or substitute benchmark score is used.

Benchmark variants are kept distinct: SWE-bench Pro v2 (Hard) is not relabelled as original SWE-bench Pro, and Terminal-Bench 4.0 is not substituted for Terminal-Bench 2.1.

## Local reproduction status

This repository update records the provider's published evaluation data. It does not claim that these values were measured on the RTX 5070. The model card recommends 32 GB or more VRAM; the target RTX 5070 has 12 GB. A local reproduction would require a selected quantized checkpoint, a documented offload configuration, pinned dataset revisions, runtime and harness versions, complete command lines, and evaluator logs.
