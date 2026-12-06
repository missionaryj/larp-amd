# Submission stage probe

Set `RUST_SUBMIT_PROFILE=1` for a test run and keep `RUST_LOG=info`. Every five
seconds the log reports the twelve submission stages with the most total time
and their call counts. This adds clock reads and atomic accounting, so use it
to locate a bottleneck, then disable it for frame-rate comparisons.

The probe is opt-in and is not a performance fix. The normal release path has
only one cached environment check at each stage transition. Tracy tracing
continues to work as before.
