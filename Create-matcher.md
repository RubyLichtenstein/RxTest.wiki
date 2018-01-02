### For creating matcher we have 3 options
1. From scratch
2. Wrap existing matcher
3. Combine matchers with And/Or

#### 1. From scratch
Using `com.rubylichtenstein.rxtest.matchers.CreateMatcher::createMatcher()`

```kotlin
import com.rubylichtenstein.rxtest.matchers.*

fun <T, U : BaseTestConsumer<T, U>> createMatcher(assertion: (BaseTestConsumer<T, U>) -> Boolean,
                                                  failMessage: String)
        : Matcher<BaseTestConsumer<T, U>> {
```
Examples
- Assert emitted more values than X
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
- Assert emitted less values than X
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
- Create matcher for empty observer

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