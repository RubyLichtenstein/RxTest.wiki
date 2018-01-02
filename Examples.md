Assertions code example

- complete()
```kotlin
Observable.just("Hello RxTest!")
    .test {
        it should complete()
    }
```
- notComplete()
```kotlin
PublishSubject.create<String>()
    .test {
       it should notComplete()
     }
```
- error(error: Throwable)
```kotlin
val assertionError = AssertionError()
PublishSubject.create<String>()
        .apply {
            onError(assertionError)
        }
        .test {
            it shouldHave error(assertionError)
        }
```
- error(errorClass: Class<out Throwable>)
```kotlin
PublishSubject.create<String>()
        .apply {
            onError(AssertionError())
        }
        .test {
            it shouldHave error(AssertionError::class.java)
        }
```
- error(errorPredicate: (Throwable) -> Boolean)
```kotlin
val assertionError = AssertionError()
PublishSubject.create<String>()
        .apply {
            onError(assertionError)
        }
        .test {
            it shouldHave error(Predicate { it == assertionError })
        } 
```
- noErrors()
```kotlin
PublishSubject.create<String>()
        .test {
            it shouldHave noErrors()
        } 
```
- value(t: T)
```kotlin
val value = "a"
val obs = Observable.just(value)
obs.test {
    it shouldHave value(value)
}

obs.test {
    it shouldEmit value
}
```
- `value(predicate: (T) -> Boolean)` 
```kotlin

```
- `values(vararg values: T)` 
```kotlin

```
- `valueSequence(sequence: Iterable<T>)` 
```kotlin

```
- `valueSet(set: Collection<T>)` 
```kotlin

```
- `valueOnly(vararg values: T)` 
```kotlin

```
- `valueCount(count: Int)` 
```kotlin

```
- `never(t: T)` 
```kotlin

```
- `never(predicate: (T) -> Boolean)` 
```kotlin

```
- `valueAt(index: Int, value: T)` 
```kotlin

```
- `valueAt(index: Int, valuePredicate: (T) -> Boolean)` 
```kotlin

```
- `empty()` 
```kotlin

```
- `timeout()` 
```kotlin

```
- `noTimeout()` 
- `subscribed()` 
- `notSubscribed()` 
- `failure(errorPredicate: (Throwable) -> Boolean, vararg values: T)` 
- `failure(error: Class<out Throwable>, vararg values: T)` 
- `failureAndMessage(error: Class<out Throwable>, message: String, vararg values: T)` 
- `result(vararg values: T)` 
- `terminate()` 