**To add a new drink:**

If the drink can simply be made from a existing base drink plus some material, register it by adding the following code to `InputHandler`'s constructor

`addBevClass("_BEVERAGE-NAME_", _BASE-DRINK-CLASS.class_, _OPTIONAL-MATERIALS-SEPARATED-BY-COMMA_);`
Example: `addBevClass("cappuccino", Espresso.class, WhipCream.class);`


If the drink requires a new base drink, create a new class extending either `CoffeBeverage` or `TeaBeverage`, depending on which type of beverage it is. The new class have to implement the `getDescription()` method, which should return description of the base drink. If a custom cost is needed, the cost() function can be overridden. The new drink can then be registered in `InputHandler` class.

**To add a new ingredient:**

Create a new class extending `BeverageWithIngredient`. In the constructor, append `description` with description of the new ingredient. Override the cost() function to add appropriate cost.

**To add a new size**

In CoffeeBased and/or TeaBased, depending on what kind of beverage the new size is for, register the new size by adding the following code to the constructor:

`mSizeCost.put("_SIZE-NAME_", _SIZE-FACTOR_);`
Example: `mSizeCost.put("grand", 0.9);`
