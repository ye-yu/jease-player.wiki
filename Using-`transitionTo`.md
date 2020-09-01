The property `transitionTo` is for setting different transition point inside of 
the bound. For example, if the bound is set to `[2, 6]` and the `transitionTo`
is set to `5`, the ease player will calculate the same number of frames
but only until `5`. If the `transitionTo` property is set before reaching
the end of the frame, the ease player will start from the intermediate value
and calculate another frames until reaching the new `transitionTo`.

For example,

```kotlin
import io.github.yeyu.easing.EaseInImpl
import io.github.yeyu.easing.easeplayer.FramefulEasePlayer
import io.github.yeyu.easing.function.QuadraticFunction

val from = 0.5
val to = 1.4

val frames = 20
val easePlayer = FramefulEasePlayer(from, to, 20) { f: Double, t: To ->
    EaseInImpl(f, t, QuadraticFunction)
}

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
