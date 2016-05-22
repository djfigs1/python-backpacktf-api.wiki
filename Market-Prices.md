# Setup
Creating an instance of MarketPrices requires an api key, however the App-ID is optional. By default, the app-id is 440 (Team Fortress 2). 

    from pyPackTF.market import MarketPrices
    mp = MarketPrices(API Key, App-ID)

# Function List

###  `MarketPrices.isResponseSuccessful()`
Returns `True` if the request was successful, `False` otherwise.

###  `MarketPrices.getFailureMessage()`
Gives an explanation as to why the request wasn't successful.

###  `MarketPrices.getServerTime()`
Returns the time that the server received the request

###  `MarketPrices.requestMarketPrices()`
Sends a request for market prices. Use this when you want to update the prices, as calling `MarketPrices.getMarketItems()` will **NOT** update it.

###  `MarketPrices.getMarketItems()`
Returns a list of Market Items. See MarketItem for documentation.

# Usage

A standard backpack.tf response includes if the request was successful, a failure message if the request wasn't successful, and the time of the request. 

    >>> mp = MarketPrices('sample invalid key')
    >>> print mp.isResponseSuccessful()
    False

    >>> print mp.getFailureMessage()
    This API Key is not valid.
  
    >>> print mp.getServerTime()
    1463942972
  
***

    >>> mp = MarketPrices('XXXXXXXXXXXXXXXXXXXXXXXX')
    >>> items = mp.getMarketItems()
    >>> for item in items:
            print item.getName()
        
    Festive Coffin Nail Scattergun (Minimal Wear)
    Strange Festive Corsair Scattergun (Factory New)
    Strange Festive Professional Killstreak Shot to Hell Scattergun (Field-Tested)
    Macabre Web Scattergun (Factory New)
    Strange Killstreak Silver Botkiller Scattergun Mk.I
    ...
    
***
   
Sample variable item with an instance of MarketItem
    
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


  