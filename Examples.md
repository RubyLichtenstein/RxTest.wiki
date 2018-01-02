- ### complete()
```kotlin
Observable.just("Hello RxTest!")
    .test {
        it should complete()
    }
```
- ### notComplete()
```kotlin
PublishSubject.create<String>()
    .test {
       it should notComplete()
     }
```
- ### error(error: Throwable)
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
- ### error(errorClass: Class<out Throwable>)
```kotlin
PublishSubject.create<String>()
        .apply {
            onError(AssertionError())
        }
        .test {
            it shouldHave error(AssertionError::class.java)
        }
```
- ### error(errorPredicate: (Throwable) -> Boolean)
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
- ### noErrors()
```kotlin
PublishSubject.create<String>()
        .test {
            it shouldHave noErrors()
        } 
```
- ### value(t: T)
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
- ### value(predicate: (T) -> Boolean)` 
```kotlin
val value = "a"
val obs = Observable.just(value)

obs.test {
    it shouldHave value(Predicate { it == value })
}

obs.test {
    it shouldEmit Predicate { it == value }
}
```
- ### values(vararg values: T) 
```kotlin
val obs = Observable.just("Hello", "RxTest")

obs.test {
    it shouldEmit values("Hello", "RxTest")
}

obs.test {
    it shouldEmit values("Hello", "RxTest")
}
```
- ### valueSequence(sequence: Iterable<T>) 
```kotlin
val valueSequence = listOf("Hello", "RxTest")
val obs = Observable.fromIterable(valueSequence)

obs.test {
    it shouldEmit valueSequence(valueSequence)
}
```
- ### valueSet(set: Collection<T>) 
```kotlin
val valueSequence = listOf("Hello", "RxTest")
val obs = Observable.fromIterable(valueSequence)

obs.test {
    it shouldEmit valueSet(valueSequence)
}
```
- ### valueOnly(vararg values: T) 
```kotlin
ReplaySubject.create<String>()
        .also {
            it.onNext("Hello")
            it.onNext("Kotlin")
        }
        .test {
            it shouldEmit valueOnly("Hello", "Kotlin")
        }

```
- ### valueCount(count: Int) 
```kotlin
Observable.just("Bloop")
        .test {
            it shouldHave valueCount(1)
        }
```
- ### never(t: T) 
```kotlin
val value = "a"
val never = "b"
val obs = Observable.just(value)
val valuePredicate = Predicate { v: String -> v == never }

    obs.test {
        it should never(never)
    }

    obs.test {
        it shouldNeverEmit never
    }

```
- ### never(predicate: (T) -> Boolean) 
```kotlin
val value = "a"
val never = "b"
val obs = Observable.just(value)
val valuePredicate = Predicate { v: String -> v == never }

    obs.test {
        it should never(valuePredicate)
    }

    obs.test {
        it shouldNeverEmit valuePredicate
    }

```
- ### valueAt(index: Int, value: T)
```kotlin
val value0 = "a"
val value1 = "b"
val obs = Observable.just(value0, value1)

obs.test {
    it shouldHave valueAt(0, value0)
    it shouldHave valueAt(1, value1)
}

```
- ### valueAt(index: Int, valuePredicate: (T) -> Boolean) 
```kotlin
val value0 = "a"
val value1 = "b"
val obs = Observable.just(value0, value1)

obs.test {
    it shouldHave valueAt(0, Predicate { value -> value == value0 })
    it shouldHave valueAt(1, Predicate { value -> value == value1 })
}
```
- ### empty() 
```kotlin
PublishSubject.create<String>()
        .test {
            it shouldBe empty()
        }
```
- ### timeout() 
```kotlin
val scheduler = TestScheduler()
Observable
        .interval(100, TimeUnit.MILLISECONDS, scheduler)
        .test {
            it.await(50, TimeUnit.MILLISECONDS)
            it shouldHave timeout()
        }
```
- ### noTimeout()
```kotlin
val scheduler = TestScheduler()
Observable
        .interval(100, TimeUnit.MILLISECONDS, scheduler)
        .test {
            it shouldHave noTimeout()
        }
``` 
- ### subscribed()
```kotlin
Observable.just("Wabba Labba!")
        .apply {
            subscribe({ })
            test {
                it should subscribed()
            }
        }
```  
- ### notSubscribed()
```kotlin
TestObserver<String>()
        .apply { 
            should(notSubscribed())
        }
```  
- ### failure(errorPredicate: (Throwable) -> Boolean, vararg values: T)
```kotlin
val value0 = "a"
val value1 = "b"
val errorMessage = "Error"
val error = Throwable(errorMessage)
val obs = ReplaySubject.create<String>()
        .also {
            it.onNext(value0)
            it.onNext(value1)
            it.onError(error)
        }

obs.test {
    it shouldHave failure(Predicate { true }, value0, value1)
}
```  
- ### failure(error: Class<out Throwable>, vararg values: T)
```kotlin
val value0 = "a"
val value1 = "b"
val errorMessage = "Error"
val error = Throwable(errorMessage)
val obs = ReplaySubject.create<String>()
        .also {
            it.onNext(value0)
            it.onNext(value1)
            it.onError(error)
        }

obs.test {
    it shouldHave failure(Throwable::class.java, value0, value1)
}
```  
- ### failureAndMessage(error: Class<out Throwable>, message: String, vararg values: T)
```kotlin
val value0 = "a"
val value1 = "b"
val errorMessage = "Error"
val error = Throwable(errorMessage)
val obs = ReplaySubject.create<String>()
        .also {
            it.onNext(value0)
            it.onNext(value1)
            it.onError(error)
        }

obs.test {
    it shouldHave failureAndMessage(Throwable::class.java, errorMessage, value0, value1)
}
```  
- ### result(vararg values: T)
```kotlin
val value0 = "a"
val value1 = "b"
val values = listOf(value0, value1)
Observable.just(values)
        .test {
            it shouldHave result(values)
        }
```  
- ### terminate()
```kotlin
Observable.just(item0)
        .test {
            it should terminate()
        }
Observable.error<String>(Throwable())
        .test {
            it should terminate()
        }
```  