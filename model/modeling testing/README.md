# Benchmark data catalogue

This directory keeps two different forms of benchmark data separate.

## Synthetic pipeline fixtures

The Qwen3.5 9B, Qwen3 8B, DeepSeek R1 Distill Qwen 7B, and MiMo-7B-RL directories contain generated fixture records for testing JSON parsing, aggregation, comparison views, and report formatting.

- 4 models × 6 benchmark labels, with 200 fixture rows per combination.
- Fixture records are marked `synthetic: true` and `result_type: "synthetic_fixture"`.
- `FIXTURE-` identifiers are generated placeholders, not official benchmark instance identifiers.
- These fixtures are not benchmark execution results.

## Inkling 2 Mini published evaluation record

The `Inkling-2-Mini/` directory stores coding benchmark scores published by Thinking Machines Lab and maps them to the dataset repository IDs and evaluation task IDs in the Hugging Face evaluation registry.

- The dataset ID identifies the benchmark dataset.
- The evaluation task ID identifies the registered metric/task.
- The registry commit identifies the metadata record; it is not a benchmark run ID.
- The provider's published scores are not local RTX 5070 measurements.
- Missing or mismatched results are represented as JSON `null`.
- Benchmark versions remain separate.

## Evidence required for a local run

A locally measured result requires a pinned model checkpoint and quantization, dataset revision, runtime and harness versions, hardware/software configuration, exact command, task-level evaluator outputs, and retained logs.
