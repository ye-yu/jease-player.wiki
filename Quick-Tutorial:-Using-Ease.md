This is how you can use the easing function. The easing bound is versatile
as the `from` value does not have to be lower than the `to` value.

```kotlin
import io.github.yeyu.easing.EaseInImpl
import io.github.yeyu.easing.function.QuadraticFunction
import io.github.yeyu.easing.interpolator.DoubleToDoubleInterpolator

val from = 0.5
val to = 1.4
val easeIn = EaseInImpl(from, to, QuadraticFunction, DoubleToDoubleInterpolator)

val frames = 20

for(i in 0 until frames) {
    val at = i.toDouble() / (frames - 1) // do - 1 for creating domains of [0, 1]
    val next = easeIn.next(at)
    println("Animation: $next")
}
```

This will output:

```
Animation: 0.5
Animation: 0.5024930747922438
Animation: 0.509972299168975
Animation: 0.5224376731301938
Animation: 0.5398891966759003
Animation: 0.5623268698060941
Animation: 0.5897506925207756
Animation: 0.6221606648199446
Animation: 0.6595567867036011
Animation: 0.7019390581717451
Animation: 0.7493074792243767
Animation: 0.8016620498614958
Animation: 0.8590027700831024
Animation: 0.9213296398891966
Animation: 0.9886426592797783
Animation: 1.0609418282548475
Animation: 1.1382271468144043
Animation: 1.2204986149584487
Animation: 1.3077562326869803
Animation: 1.4
```

In this ease-in function, we used a quadratic function to interpolate the ease-in animation.
As a result, we can see in the console that the value of `next` grows in polynomial of power 2.
