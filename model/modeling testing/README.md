# Benchmark data and fixtures

This directory contains two distinct kinds of benchmark data. Do not mix them.

## Synthetic task-level fixtures

The following four model directories contain deterministic synthetic task-level fixtures for validating JSON parsing, aggregation, comparison views and report formatting:

- 4 models × 6 benchmarks; 200 fixture records per combination (4,800 records total).
- Every record and summary carries `synthetic: true` and `result_type: "synthetic_fixture"`.
- IDs use `FIXTURE-`; they are not official benchmark instance IDs.
- Records do not contain official task prompts, patches, hidden tests or evaluator outputs.
- `fixture_count` is the generated fixture row count, not the official benchmark dataset size.

These fixtures are suitable for software/demo validation, not as evidence of benchmark execution.

## Publisher-reported evidence

The `Inkling-2-Mini/` directory contains source-attributed public benchmark results and explicit nulls where a matching result was not found in the publisher's evaluation table.

- Publisher-reported scores are not independent replications and are not local RTX 5070 measurements.
- Missing scores are represented as JSON `null`, never as zero or an invented estimate.
- Different benchmark variants (for example, original SWE-bench Pro versus SWE-bench Pro v2 Hard) are kept separate.
- No synthetic task-level records are generated for Inkling 2 Mini.

## What counts as a real benchmark result

A local result requires the model checkpoint and quantization, pinned benchmark dataset/version, runtime and hardware configuration, evaluator/harness version, run logs, and reproducible pass/fail outputs. Until those exist, do not describe a score as measured on the target hardware.
