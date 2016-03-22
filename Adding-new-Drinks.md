To add a new drink:

If the drink can simply be made from a existing base drink plus some material, register it by adding the following code to `InputHandler`'s constructor

`addBevClass("_BEVERAGE-NAME_", _BASE-DRINK-CLASS.class_, _OPTIONAL-MATERIALS-SEPARATED-BY-COMMA_);`

If the drink requires a new base drink, create a new class extending either `CoffeBeverage` or `TeaBeverage`, depending on which type of beverage it is. The new drink can then be registered in `InputHandler` class.