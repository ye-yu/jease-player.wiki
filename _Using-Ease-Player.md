Ease Player is a utility class to iterate through the values of the easing
from the defined number of frames. This ease player will calculate the next
frame at each `next()` call. Therefore, [this code](Quick-Tutorial:-Using-Ease) will be transformed into:

```kotlin
import io.github.yeyu.easing.EaseInImpl
import io.github.yeyu.easing.easeplayer.EasePlayer
import io.github.yeyu.easing.function.QuadraticFunction

val from = 0.5
val to = 1.4

val frames = 20
val easePlayer = EasePlayer(from, to, 20) { f: Double, t: To ->
    EaseInImpl(f, t, QuadraticFunction)
}

for(i in 0 until frames) {
    val next = easePlayer.next() // no longer providing at
    println("Animation: $next%")
}

easePlayer.next() // throws NoSuchElementException
```
