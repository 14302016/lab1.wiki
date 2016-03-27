`Beverage`

This is the base class for all beverage, including `BeverageWithIngredient`.

The following public function is guaranteed to be available under this class:
`cost()` - returns the cost of this beverage.
abstract `getDescription()` - returns the Description of this beverage
abstract `setSize()` - returns the size string of this beverage. This function is use by the classes implementing `SizeFactor` to determine price according to size.

Base beverages do not extend this class directly. Instead, they extends either a subclass of this class, discriminating drinks into different types. This is to allow differentiating cost function by drink type.

Known direct subclasses:
`BeverageWithIngredient`
`CoffeeBeverage `- Superclass to all coffee based drinks
`TeaBeverage `- Superclass to all tea based drinks
