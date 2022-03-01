## Conditional Validation

![Conditional](https://user-images.githubusercontent.com/81313844/156263941-7bec111f-4c78-4f45-bcc6-d933b8adb0ac.jpg)

For situation where you need to verify a condition before validating, you can use the `ConditionalValidation()` extension method to pass your predicates and validations in a if/elseif/else ladder. The validation can be nested, although I would recommend breaking nested validation into fragments as shown here.

## Foreach Validation

![Foreach](https://user-images.githubusercontent.com/81313844/156265525-221ce4ca-ef70-40a2-ac28-ae8e67010e65.jpg)

You can run validations foreach item in a collection in the style of a Linq `Select()` by using the `ValidateForeach()` method, and chaining our validations as usual.

