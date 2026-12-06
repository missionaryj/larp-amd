# Sparse page copy planner experiment

The prior compact range index was slower in gameplay despite a promising
synthetic result. This branch starts from the original tree planner and adds
an exact byte coverage map for small copy batches. Each touched 4 KiB page
has a 4,096-bit mask. The planner tracks copies covered by later copies and
copies that overlap earlier copies in the current run. Unusually large
copies or batches fall back to the original tree planner.

A differential test compares ordered copy runs with the original planner
across random overlaps, buffers, and page boundaries. In one synthetic
8,000-copy run, the tree took 1.87 ms and the page map 0.53 ms. The in-game
planner time and frame rate still need comparison before this branch is
promoted. `RUST_SUBMIT_PROFILE=1` logs page-plan and fallback counts.
