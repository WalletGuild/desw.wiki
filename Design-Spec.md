### Transaction Network Plugins

A plugin system has been developed whereby transaction networks like Bitcoin and Dash can be made available via a common interface. For a simple example of this interface, see [the mock plugin](https://github.com/deginner/desw/blob/master/desw/plugin.py#L52). A more full-featured example is [desw-bitcoin](https://github.com/deginner/desw-bitcoin).

##### Plugin Names

Each plugin should be named `desw_NAME` where `NAME` is the name of the plugin. If it is in `config.ini`, and it is installed, then the plugin be automatically loaded by the `desw.plugin.load_plugins` function.

##### Static Keys

Each plugin is expected to have two static keys: `CURRENCY` and `NETWORK`. `CURRENCY` is the currency code this plugin supports, and `NETWORK` is the name of the transaction network. i.e. currency BTC, network Bitcoin

##### Plugin Functions
Each plugin must implement these functions: `get_new_address`, `validate_address`, and `send_to_address`.

`get_new_address` takes no arguments, and returns a new address from the user's account.

`validate_address` takes an address, and optional network argument. If the address is valid for the given network, then `True` will be returned, otherwise `False`.

`send_to_address` takes an amount and an address for arguments. If successful, a unique transaction ID should be returned.

##### Crediting Accounts

The final requirement for a plugin is to create `Credit` records corresponding to incoming transactions, and to call `desw.process_credit` with each. This will update the user balance, processing the deposit for desw.

### Database

For a database, this project will use SQLAlchemy, which is compatible with many SQL databases. This is standard, when using [flask-bitjws](https://github.com/deginner/flask-bitjws), and also allows use of [sqlalchemy-login-models](https://github.com/deginner/sqlalchemy-login-models).

Tables/Models to use:

 + User
 + UserKey
 + Balance
 + Address
 + Credit
 + Debit

For table details, see code.

### HTTP API

The HTTP API will use bitjws for authentication, and swagger to describe itself. This is the standard [flask-bitjws](https://github.com/deginner/flask-bitjws) setup, and that package will simplify development. Each of the plugin commands (except address validation, which can be done locally) should be available via the API.

+ [ ] Get new address
+ [ ] Send to address
+ [ ] Get transaction history/details
+ [ ] HTTP callbacks for balance and transfer notifications

### Websocket API

![API Framework](http://i.imgur.com/WwsfkV6.jpg)

Balance and transfer notifications should be made available via websocket API. To do this, the [bitjws-sockjs-server](https://github.com/deginner/bitjws-sockjs-server) project should be used. This service will listen for notifications on a message queue and publish them to subscribed, authenticated listeners.