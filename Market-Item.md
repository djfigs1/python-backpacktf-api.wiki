#Setup
A MarketItem is created through the MarketPrices class with the `MarketPrices.getMarketItems()` function.

    >>> mp = MarketPrices('XXXXXXXXXXXXXXXXXXXXXXXX')
    >>> items = mp.getMarketItems()
    
#Function List

### `MarketItem.getName()`
Returns the name of the item.

### `MarketItem.getLastUpdated()`
Returns the time that the item was updated.

### `MarketItem.getQuantity()`
Returns the quantity of the item on the Steam Community Market.

### `MarketItem.getValue()`
Returns the number of cents the item is worth.

### `MarketItem.getFormatedValue()`
Returns the raw value form in USD format.

# Usage
Sample MarketItem usage.
    
    >>> print item.getName()
    Strange Scattergun
    
    >>> print item.getValue()
    70
    
    >>> print item.getFormatedValue()
    0.70

    >>> print item.getQuantity()
    70

    >>> print item.getLastUpdated()
    1463942972

