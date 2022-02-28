# Monkey validator

This framework aims at making validation easy, fluent and versatile.

### Types of Validation

1) On The Fly:
Use this type of validation anywhere in your code. Just called the `GetValidator()` on any object and start chaining your validation.


2) Reusable:
Create an ad-hoc validator class inheriting from `CustomMonkeyValidatorBase<T>` and build your validator in the abstract `SetupValidator()` method.
![Reusable](https://user-images.githubusercontent.com/81313844/155906175-2eb5562d-5256-4781-829a-9fdc58abcd4c.png)


