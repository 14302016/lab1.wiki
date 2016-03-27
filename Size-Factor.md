`SizeFactor`

This is an interface which provides the function `sizeCost(String size)`.

This function returns the appropriate cost multiplier for the size given.

Developer seeking to add a size to a drink type should do so in the implementing classes of this interface.

Known implementing classes:
```
CoffeeBased
TeaBased
```