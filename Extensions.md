### Extensions are extension functions for each one of the reactive types that let us write our test code inside `test` block.

```kotlin
Maybe.test{
      it should <Matcher>
}
```

```kotlin
Single.test{
      it should <Matcher>
}
```

```kotlin
Observable.test{
      it should <Matcher>
}
```

```kotlin
Completable.test{
      it should <Matcher>
}
```

```kotlin
Flowable.test{
      it should <Matcher>
}
```