### For creating custom matchers we have 3 options

1. Create matcher from scratch
2. Wrap existing matcher
3. Combine matchers with And/Or

#### 1. Create matchers from scratch
RxTest provides you function for creating matchers, the function located at:

`com.rubylichtenstein.rxtest.matchers.CreateMatcher::createMatcher()`

and have 2 parameters 
1. `assertion: (BaseTestConsumer<T, U>) -> Boolean` - function from BaseTestConsumer to boolean, should return true for success.
2. `failMessage: String` - the message to show in case of failure.

Create matcher signature:
 
```kotlin
import com.rubylichtenstein.rxtest.matchers.*

fun <T, U : BaseTestConsumer<T, U>> createMatcher(assertion: (BaseTestConsumer<T, U>) -> Boolean,
                                                  failMessage: String)
        : Matcher<BaseTestConsumer<T, U>> {
```
Examples:

- Assert emitted more than X values 
```kotlin
import com.rubylichtenstein.rxtest.matchers.*

fun <T, U : BaseTestConsumer<T, U>> moreValuesThen(count: Int)
    = createMatcher<T, U>({ it.values().size > count },
                          failMessage = "Emited Less values then $count")
                          
Observable.just("Hello", "RxTest")
        .test {
            it shouldEmit moreValuesThen(1)
        }                          
```
- Assert emitted less than X values.

```kotlin
import com.rubylichtenstein.rxtest.matchers.*

fun <T, U : BaseTestConsumer<T, U>> lessValuesThen(count: Int)
    = createMatcher<T, U>({ it.values().size < count },
                          failMessage = "More values then $count")    
                          
Observable.just("Hello", "RxTest")
        .test {
            it shouldEmit lessValuesThen(3)
        }                             
```

#### 2. Wrap existing matcher

- Create matcher for observer that not emitted any values yet.

```kotlin
fun <T, U : BaseTestConsumer<T, U>> noValues() = valueCount<T, U>(0)

Observable.empty<String>()
        .test {
            it shouldHave noValues()
        }
```

#### 3. Combine matchers with And/Or

```kotlin
import com.rubylichtenstein.rxtest.matchers.*

fun <T, U : BaseTestConsumer<T, U>> errorOrComplete(error: Throwable)
            = error<T, U>(error) or complete<T, U>()
```

```kotlin
import com.rubylichtenstein.rxtest.matchers.*

fun <T, U : BaseTestConsumer<T, U>> valueCountBetween(min: Int, max: Int) 
            = moreValuesThen<T, U>(min) and lessValuesThen<T, U>(max)

```