The current Jeasing library is not frame-per-second(FPS) friendly as
the number of frame does not scale to the rate of FPS. That is, the lower
the FPS, the slower the time taken for the animation to complete.

Will fix this by adding another class that infer next frame back on
system time deltas.