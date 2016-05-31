### Transaction Network Plugins

A plugin system should be developed whereby transaction networks like Bitcoin and Dash can be made available via a common interface. For an example of this interface, see [the mock plugin](https://github.com/deginner/desw/blob/master/desw/plugin.py#L52).

+ [ ] Get new address
+ [ ] Validate address
+ [ ] Send to address
+ [ ] Users can specify fee for sending
+ [ ] Get transaction history/details

### API

This service is intended to be accessed via an API. The API will use bitjws authentication, and should use both HTTP and websockets. Authenticated Users should be able to transact with each other, as well as with valid parties on Transaction Networks.

 + [ ] flask-bitjws HTTP API
 + [ ] bitjws-sockjs-server websocket API
 + [ ] All of the plugin interface commands available
 + [ ] Internal transfers
 + [ ] Balance and history queries

Like with other flask-bitjws APIs, SQLAlchemy should be used to store data like user balances, addresses, transfers, etc..