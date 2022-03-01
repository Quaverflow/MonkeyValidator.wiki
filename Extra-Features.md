## Conditional Validation

![Conditional](https://user-images.githubusercontent.com/81313844/156263941-7bec111f-4c78-4f45-bcc6-d933b8adb0ac.jpg)

For situation where you need to verify a condition before validating, you can use the `ConditionalValidation()` extension method to pass your predicates and validations in a if/elseif/else ladder. The validation can be nested, although I would recommend breaking nested validation into fragments as shown [here](https://github.com/Quaverflow/MonkeyValidator/wiki/Validation-Fragments#breaking-down-validation-rules).

## Foreach Validation

![Foreach](https://user-images.githubusercontent.com/81313844/156265525-221ce4ca-ef70-40a2-ac28-ae8e67010e65.jpg)

You can run validations foreach item in a collection in the style of a Linq `Select()` by using the `ValidateForeach()` method, and chaining our validations as usual.

## Custom Validation Rules

![Custom](https://user-images.githubusercontent.com/81313844/156265850-d1ba7bc4-9fe6-492d-b7d3-e5452a15d4e4.jpg)

For one time rules that are not provided out of the box, you can use a `CustomRule()` and pass in a predicate. Should it fail, it will be pushed into the error List like the rest.

## Short Circuit

![FailFast](https://user-images.githubusercontent.com/81313844/156266016-a8f87be4-1a65-46b5-a68f-44862573bcf2.jpg)

If failing a rule should cause the validation to short circuit, you can use the `FailFastIf()` method and pass in a predicate and the exception to throw in case of failure.

## Chaining

![Chaining](https://user-images.githubusercontent.com/81313844/156266329-af067071-818a-4282-8505-9705f248000b.jpg)

In many situations, you might want to separate the validation in different Validators. In order to chain them, all you need to do is to call `Chain()` in as part of the validation rules. There is no limit to the amount of chains you can create and if the chained validator contains chains as well, those will be triggered as well. 

## Custom On Fail Behaviour

![CustomAction](https://user-images.githubusercontent.com/81313844/156267046-f04a8d4f-f0aa-4f01-9db7-fac3011cefdf.jpg)

To get total control over what happens upon validation failure, you can use this overload `Execute(Action<List<string>> onValidationFailed, bool throwMonkeyException = false)`. This will give you access to the list of errors and bypass the exception on failure.

![ActionInjection](https://user-images.githubusercontent.com/81313844/156267184-8c3cccd0-5685-44d9-8415-3288737f7ee0.jpg)

If you need to inject something (like a logger) before the exception is thrown, you can use the overload `Execute(Action<List<string>> onValidationFailed, bool throwMonkeyException = false)` and set the `throwMonkeyException` to `true`.
