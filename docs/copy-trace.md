# Capture real copy planner batches

For a diagnostic run, set `RUST_COPY_TRACE=1`. Once gameplay is active, create
an empty `capture-copy-trace.flag` file in the launcher's current directory.
The layer collects the first 64 copy queue batches with at least 100 copies,
then writes `copy-trace.csv` on a background thread. The file contains batch
number, ordinal buffer ID, destination offset, and copy length. It contains
no pointers, game files, or byte contents.

The trace is for offline planner benchmarks. Capturing adds allocation and
should remain off during FPS comparisons.

Set `RUST_COPY_TRACE_FILE` to the CSV path and run the ignored
`replay_captured_copy_batches` unit test to see batch sizes, alignment, run
counts, and planner time on the captured workload.
