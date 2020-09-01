Any instance of `EasePlayer` will throw an exception if called again after
reaching the maximum number of frames. Here are other players that might be
useful if you are expecting to call `next()` infinitely many times.

  - `PersistentEasePlayer` - replays the last frame after reaching the end of the frame
  - `RollingEasePlayer` - replays the animation from the start after reaching the end of the frame
  - `ReversingEasePlayer` - reverse the animation after at the end and at the start of the frame
