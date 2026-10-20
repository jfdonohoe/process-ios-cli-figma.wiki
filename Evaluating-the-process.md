The process is measured like a product, cheapest check first.
- **Mechanical checks:** `tests/hooks-test.sh` after any hook edit (18 checks), `review-agent-evaluator` after any reviewer edit, and `/context` to watch the size of always-loaded files.
- **Per-task log:** one line per task in `_reports/process-log.md` with tokens, turns, corrections, rework, escaped defects and the rule or hook that fired. A rule earns its place when its number improves.
- **Benchmark task:** a fixed representative change run end to end in a fresh session, quarterly or after a big process change, compared with the previous configuration run the same day.
- **Monthly review:** read the process log, the ledger and the preview-tracker report; cut rules that never fire, promote rules that keep being broken into hooks, record changes in the ledger, and repeat the online comparison twice a year.
