# WARNING, if a user doesn't have a value for one of the keys of the backpack.tf api (example, a non-vac banned user won't return ban_vac) it will result in a KeyError. This will be fixed later.

# Setup

A BPKUser is returned from the `UserRequester.getBPKUsers()` function.

    >>> from pyPackTF import UserRequester
    >>> UR = UserRequester()
    >>> bpkuser = UserRequester.getBPKUsers('STEAM ID HERE')

# Function List

### `BPKUser.getSuccess()`
Returns true if the user is valid.

### `BPKUser.getSteamID()`
Returns the SteamID of the user

### `BPKUser.getName()`
Returns the name of the user

## Warning, the following may result in a KeyError, will be fixed in a future update.

### `BPKUser.getBackpackValue(id)`
Returns the backpack value of a game id.

### `BPKUser.getBackpackUpdate(id)`
Returns the time that a backpack was last updated.

### `BPKUser.getBackpackTFBanned()`
Returns true if the user is banned on backpack.tf

### `BPKUser.getBackpackTFReputation()`
Returns the backpack.tf reputation of the user.

### `BPKUser.getBackpackTFGroup()`
Returns whether or not the user is in the backpack.tf Steam Group.

### `BPKUser.getBackpackTFPositiveTrust()`
Returns the positive trust of a user on backpack.tf

### `BPKUser.getBackpackTFNegativeTrust()`
Returns the negative trust of a user on backpack.tf

### `BPKUser.getSteamRepScammer()`
Returns true if a user is a SteamRep Scammer.

### `BPKUser.getBanEconomy()`
Returns true if the user is trade banned.

### `BPKUser.getBanCommunity()`
Returns true if the user is community banned.

### `BPKUser.getBanVAC()`
Returns true if the user is V.A.C. banned.




