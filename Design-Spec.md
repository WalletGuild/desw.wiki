### Transaction Network Plugins

A plugin system should be developed whereby transaction networks like Bitcoin and Dash can be made available via a common interface. For an example of this interface, see [the mock plugin](https://github.com/deginner/desw/blob/master/desw/plugin.py#L52).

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