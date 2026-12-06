# RX 7700 XT / Ryzen 7 7700X investigation

The local setup is 1920x1080, FSR Quality, frame generation off, and a 60 FPS
limit. The tested AMD-3 build is based on `3f3763a` with the view-finish guard
in this branch.

The `experiment/batched-refresh` branch grouped independent host-buffer
refreshes into jobs of 16. It compiled and launched, but the gameplay test
did not show an improvement. We withdrew that change from this branch.

In separate 45-second gameplay samples, the baseline averaged 30.8 FPS and
the experiment's second pass averaged 27.3 FPS. The route and scene complexity
were not controlled. Within similar draw-count bands, the experiment was
about 1 to 5 FPS slower. The per-frame logs showed almost no memory-copy
time, so this refresh scheduler was the wrong target for this scene.

The baseline spent roughly 6 to 15 ms per gameplay frame preparing GPU
submissions, and heavy scenes had 7,000 to 11,000 draws per frame. The next
step is stage-level profiling of submission preparation and a same-scene
comparison before a performance change is promoted.
