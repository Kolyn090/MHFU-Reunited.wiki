# Performance and Battery

One of the more noticeable problems I encountered was how much CPU activity the iOS game could sustain even while the hunter was standing in the village.

The patch changes the way the game waits for its graphics work. Previously, it could keep asking whether the graphics operation was finished over and over. The patch lets the CPU wait without repeatedly checking for completion. The aim is to reduce unnecessary CPU work without changing how the game looks or plays.

The optimization is included in the current public patcher for all seven device profiles.

## What I observed

During development I compared approximately one minute of village-idle gameplay on my iPad Air M2, using the graphics optimization in a private MHnet build with no active multiplayer session.

| Measurement | Before | After |
|---|---:|---:|
| Recording duration | 60.54 seconds | 60.84 seconds |
| Sampled CPU time | 61.56 seconds | 9.86 seconds |
| Sampled CPU use (relative to one core) | 101.7% | 16.2% |

CPU use fell by about **84.1%** in that comparison. The percentage is measured against one CPU core, not the entire device, so it can be higher than 100%.

During separate gameplay comparisons, I estimated about **50–70% less battery consumption** after the optimization. This is an informal observation, not a controlled battery benchmark.

The two results measure different things. A reduction in CPU usage does not translate directly into a particular battery saving: the display, graphics hardware, brightness, network activity, temperature, battery condition and type of gameplay also affect consumption.

I haven't noticed a difference in normal gameplay on my optimized iPad builds, with or without MHnet. I'd like to investigate battery consumption further, including longer battery tests, frame pacing, input response and other devices. I wouldn't expect every player to see the same numbers.

[Apple's performance documentation](https://developer.apple.com/documentation/xcode/improving-your-app-s-performance) and [power measurement guidance](https://developer.apple.com/documentation/xcode/measuring-your-app-s-power-use-with-power-profiler) provide context on measuring application performance. The figures above come from my own development observations, not Apple.
