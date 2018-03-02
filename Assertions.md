### Assertions is the synthetic sugar for cleaner and more expressive tests in scala _should style_. 

#### Basic assertions
- `should <Matcher>`
- `shouldHave <Matcher>`
- `shouldBe <Matcher>`
- `shouldEmit <Matcher>`

#### Assertions for the matchers `value` and `never`
- `shouldEmit <T>`
- `shouldEmit <(T) -> Boolean>`
- `shouldNeverEmit <T>`
- `shouldNeverEmit <(T) -> Boolean>`