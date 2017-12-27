Code example for assertion on test consumer 

- Complete 
```kotlin
Observable.just("Hello RxTest!")
    .test {
        it should complete()
    }
```
- Not complete
```kotlin
PublishSubject.create<String>()
    .apply {
       onNext("Hello!")
    }
    .test {
       it should notComplete()
     }
```