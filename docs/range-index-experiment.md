# Compact range index experiment

Busy gameplay traces on the RX 7700 XT show 7,000–8,500 heap uploads and
roughly 2–2.5 ms of copy-run planning per frame. This branch replaces the
planner's per-upload `BTreeMap` interval insertions with a coordinate
compressed range tree. It keeps the old planner in test code as a reference.

A randomized differential test checks that the new planner produces the same
ordered copy runs across overlapping intervals and multiple buffers. A single
synthetic 8,000-copy run took 4.17 ms with the reference and 3.20 ms with the
new index on this machine. That timing is only a microbenchmark; gameplay
performance and stability still need testing before promotion.
