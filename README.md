# TestDelta

Fast, private, offline measurement data comparison.

Built with the Blood programming language.

## What it does

TestDelta compares numeric CSV datasets and generates
visual statistical reports without cloud processing.

- Low-memory streaming analysis
- Multi-column measurement comparison
- Mean, variance and observed ranges
- Offline HTML reports
- Original input files remain unchanged

## Measured performance

Apple Silicon, Blood v0.0.26.

| Metric | Result |
|---|---:|
| Measurements processed | 108 million |
| Input data | 1.006 GiB |
| Processing time | 2.92 seconds |
| Peak engine RSS | 2.08 MiB |

Results are from synthetic numeric CSV benchmarks.

## Availability

Currently in early evaluation for Apple Silicon Macs.

Feedback is welcome through GitHub Issues.

## Limitations

Supports restricted, unquoted numeric CSV files.
Intended for exploratory descriptive analysis only.
Not intended for safety-critical applications,
certification or automated acceptance decisions.

Copyright 2026 StreamDeltaLabs.
All rights reserved.
