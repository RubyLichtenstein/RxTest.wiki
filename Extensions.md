### *Extensions* let us write our test code inside nice test block.

We have `test` extensions function For each reactive type.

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