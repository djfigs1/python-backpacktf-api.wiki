# Setup
Creating an instance of CurrencyData will require an API-Key.
    
    >>> from pyPackTF import CurrencyData
    >>> cd = CurrencyData(API-Key)

# Function List

###  `CurrencyData.isResponseSuccessful()`
Returns `True` if the request was successful, `False` otherwise.

###  `CurrencyData.getFailureMessage()`
Gives an explanation as to why the request wasn't successful.

###  `CurrencyData.getServerTime()`
Returns the time that the server received the request

###  `CurrencyData.refreshPrices()`
Sends a request for currency data. Use this when you want to refresh the data.
