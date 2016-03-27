`BeverageWithIngredient`

Superclass: `Beverage`

This is the base class of all ingredients. It contains the variable drink, which is the base drink of which the ingredient is added to.

The base drink can either be a Beverage class, or a `BeverageWithIngredient `class.

All subclasses of this class should override its constructor with a call to `super()` and initialize the description by appending appropriate name.
Example:
`@Override`
`public IngredientName(Beverage drink)`
`{`
  `super(drink);`
  `description += " IngredientName";`
`}`

All subclasses of this class should override the `cost()` function to add appropriate cost.
Example:
`@Override`
`public double cost()`
`{`
  `return 0.6 + super.cost();`
`}`
