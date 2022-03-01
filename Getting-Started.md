# First Steps

## Inline Validation

![InLine](https://user-images.githubusercontent.com/81313844/156262870-16ff4103-5e81-43bd-b01e-944903285868.jpg)

Monkey validator exposes an api that allows you to create a validator on the fly and use it. Call the `Execute()` method to throw the validation exception.

## Reusable Validation

![Reusable](https://user-images.githubusercontent.com/81313844/156263357-b26d3c54-9195-4894-9fe9-022a3f8e5891.jpg)

For validation that needs to be reused in several places, Monkey validator offers exposes an abstract class `CustomMonkeyValidatorBase<T>`.
Upon inheriting from it, you will be forced to implement `SetupValidator(T instance)`. Use the `BuildValidator<T>(this T instance, params Func<T, IMonkeyValidator>[] rules)` to build your validation logic as shown in the picture. All validation errors are aggregated and exposed upon calling `Validate<T>(T instance)` on an instance of the validator.