# RX 7700 XT / Ryzen 7 7700X performance experiment

This branch starts from `3f3763a` of `iceboerg00/larp-amd` and includes the
view-finish stability guard used by the separate local AMD-3 build. It adds a
CPU submission optimization in `crates/larp-gpu/src/host.rs`.

Large submissions can gather thousands of independent host-buffer refreshes.
Previously each refresh became a boxed job, a queue-lock acquisition, and a
completion-lock acquisition. When a batch has at least 256 refreshes, this
build groups them in runs of 16. The same refreshes still execute, with the
same per-copy diagnostic accounting; smaller batches keep the old scheduling.
This targets CPU overhead and frame-time spikes, not shader quality or GPU
rendering work.

This is experimental. `cargo check --release -p larp` verifies compilation,
but a steady 40 FPS in gameplay has not been measured. Compare identical
scenes on this branch and AMD-3 with the F9 performance panel, especially the
1% low, 0.1% low, GPU busy share, and copy time. If the GPU is saturated,
this CPU optimization will not raise the average FPS. Keep the baseline
installation and saves until the new build has passed a gameplay check.
