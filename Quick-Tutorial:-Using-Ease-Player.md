## Using Ease Player

Ease Player is a utility class to iterate through the values of the easing
from the defined number of frames. This ease player will calculate the next
frame at each `next()` call. Therefore, [this code here](https://github.com/ye-yu/jease-player/wiki/Quick-Tutorial:-Using-Ease)
when using an ease alone will be transformed into this when using an ease player:

```kotlin
import io.github.yeyu.easing.EaseInImpl
import io.github.yeyu.easing.easeplayer.EasePlayer
import io.github.yeyu.easing.function.QuadraticFunction
import io.github.yeyu.easing.interpolator.DoubleToDoubleInterpolator

val from = 0.5
val to = 1.4
val frames = 20

val ease = EaseInImpl(from, to, QuadraticFunction, DoubleToDoubleInterpolator)
val easePlayer = EasePlayer(ease, 20)

for(i in 0 until frames) {
    val next = easePlayer.next() // no longer providing at
    println("Animation: $next%")
}

easePlayer.next() // throws NoSuchElementException
```

### Use Case

Ease Player is useful when calling a render method in a loop by
simplifying extra the calculation.

```kotlin
import io.github.yeyu.easing.EaseInImpl
import io.github.yeyu.easing.easeplayer.FramefulEasePlayer
import io.github.yeyu.easing.function.QuadraticFunction

val from = 0.5
val to = 1.4
val frames = 20

val ease = EaseInImpl(from, to, QuadraticFunction, DoubleToDoubleInterpolator)
val easePlayer = EasePlayer(ease, 20)


// to be called in every render frame
fun render() {
    val height = easePlayer.next() // may throw exception after calling 20 times
    DrawerInstance.drawNewHeight(height = height) // some imaginary object
}
```
