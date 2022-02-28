# Monkey validator

This framework aims at making validation easy, fluent and versatile.

## Types of Validation

### On The Fly:
Use this type of validation anywhere in your code. Just called the `GetValidator()` on any object and start chaining your validation.

![on the fly](https://user-images.githubusercontent.com/81313844/155906411-e0778431-a097-436c-a055-6b96f56fc32f.jpg)

### Reusable:
Create an ad-hoc validator class inheriting from `CustomMonkeyValidatorBase<T>` and build your validator in the abstract `SetupValidator()` method.

![Reusable](https://user-images.githubusercontent.com/81313844/155906175-2eb5562d-5256-4781-829a-9fdc58abcd4c.png)

validators can be chained, and the validation will pickup all errors before throwing.

![MultiChaining](https://user-images.githubusercontent.com/81313844/155907326-d66381e7-140f-4074-a21d-ddcb7cc25c3b.jpg)


## Conditional Validation

You can use an if/else if/else logic for more complex scenarios

![ConditionalValidationExample](https://user-images.githubusercontent.com/81313844/155906485-47fc448b-38a5-4493-962f-0bb5003a5f4f.png)

## Fail Fast

If you want to break the validation if a certain condition is met, you can use the `FailFastIf()` extension, which will throw immediatelly if the predicate returns false.

![failfast](https://user-images.githubusercontent.com/81313844/155906635-1b5d8066-9aa0-4fdd-8acc-cff656c5ce12.jpg)

