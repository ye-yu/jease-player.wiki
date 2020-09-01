### Defining custom function

You can define your own function in two ways:

1. Implementing `Function` interface

    ```kotlin
    import io.github.yeyu.function.Function
    object Cubic: Function {
        override fun f(x: Double): Double = x * x * x
    }  
    ```

2. Using function maker:

    This could be useful for users that don't want to create extra files for a class implementing function
    
    In Kotlin:
    
    ```kotlin
    import io.github.yeyu.function.FunctionMaker
    val cubic = FunctionMaker.create { x: Double -> x * x * x }
    ```

    In Java:

    ```java
    import io.github.yeyu.function.FunctionMaker;
    
    // ...
    Function cubic = FunctionMaker.create(x -> x * x * x)
    ```