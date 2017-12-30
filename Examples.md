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
    .test {
       it should notComplete()
     }
```