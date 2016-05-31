Welcome to the desw (De Shared Wallet) wiki!

The best place to start learning about desw is to read the [Requirements](https://github.com/deginner/desw/wiki/Requirements), [Functional Spec](https://github.com/deginner/desw/wiki/Functional-Spec), and [Design Spec](https://github.com/deginner/desw/wiki/Design-Spec).

# Roadmap

### MVP (v 0.1.0)

The MVP for this project will include an HTTP API with callbacks, a complete plugin system, as well as working implementations for Dash, Bitcoin, and Crypto Capital (not part of this repository).

### Streaming (v 0.2.0)

This update will add websocket support, and should leave for bug fixes from the MVP version.

### Cosigning (v 1.0.0)

The first major release of this project will be when cosigning is implemented. This will have to be done in coordination with a separate cosigner service, which is still a prototype. In this phase, users will only have 1 of the required 2 keys to sign transfers. The other key will be held by a cosigning service which will enforce security measures like totp 2fa codes for transfers.
