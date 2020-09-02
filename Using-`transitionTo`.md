The property `transitionTo` is for setting different transition point. For example, if the bound was to `[2, 6]` and the `transitionTo`
is set to `5`, the ease player will calculate the transition of
`[2, 5]` instead. If the `transitionTo` property is set before reaching the end of the frame, the ease player will start from the intermediate value and calculate another frames until reaching the new `transitionTo`.

For example,

```kotlin
import io.github.yeyu.easing.EaseInImpl
import io.github.yeyu.easing.easeplayer.FramefulEasePlayer
import io.github.yeyu.easing.function.QuadraticFunction
import io.github.yeyu.easing.interpolator.DoubleToDoubleInterpolator

val from = 0.5
val to = 1.4

val frames = 20
val ease = EaseInImpl(from, to, QuadraticFunction, DoubleToDoubleInterpolator)
val easePlayer = FramefulEasePlayer(ease, numberOfFrames)

// for java, use setTransitionTo()
easePlayer.transitionTo = 1.0


for(i in 0 until frames) {
    val next = easePlayer.next() // no longer providing at
    println("Animation: $next%")
}
// the last print will be "Animation: 1.0"

easePlayer.transitionTo = 0.8
easePlayer.next()
easePlayer.next()
easePlayer.next() // say the value here is 0.95

easePlayer.transitionTo = 1.4
// can now call another 20 frames
// and interpolate from 0.95 to 1.4
```
