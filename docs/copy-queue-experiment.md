# Copy queue experiment for RX 7700 XT

The opt-in submission probe showed `heapfeed_send` consuming roughly 0.8 seconds
per five seconds in heavy scenes (about 2.6 ms per frame near 34 FPS). This
branch changes two CPU parts of that path:

- The interval tracker removes touching intervals in place, avoiding a
  temporary allocation for each queued copy.
- Consecutive heap uploads are sent as one `CopyBufferRegion` only when they
  use the same upload buffer and both source and destination byte ranges are
  directly adjacent. Submission order and copied bytes remain the same.

`RUST_SUBMIT_PROFILE=1` logs uploads before and after joining, plus copy queue
planning and total send time. This branch is experimental until a same-scene
gameplay comparison shows a benefit. No game files or saves are in this repo.
