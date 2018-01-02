### Assertions are extension functions that let us write cleaner code with *should* style. 

#### basic assertions
- `should <Matcher>`
- `shouldHave <Matcher>`
- `shouldBe <Matcher>`
- `shouldEmit <Matcher>`

#### specific assertions for the matchers `value` and `never`
- `shouldEmit <T>`
- `shouldEmit <(T) -> Boolean>`
- `shouldNeverEmit <T>`
- `shouldNeverEmit <(T) -> Boolean>`