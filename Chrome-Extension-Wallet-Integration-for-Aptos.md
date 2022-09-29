# Introduction

Crypto.com | Wallet Extension now support the [Aptos blockchain](https://aptos.dev/). Crypto.com | Wallet Extension is a free web application. Using Crypto.com | Wallet Extension, a user can store and transfer assets, create and view NFTs, and interact with the decentralized applications (dApps), all on the Aptos blockchain.

This developer documentation describes how to integrate Wallet into your dApp and enable your user to connect their Wallet to the Aptos blockchain.

NOTE: Crypto.com | Wallet Extension is currently available as a browser extension on [Google Chrome](https://chrome.google.com/webstore/detail/cryptocom-wallet-extensio/hifafgmccdpekplomjjkcfgodnhcellj).

The rest of the documentation describes in detail the following steps for your dApp integration:

* Checking for Crypto.com | Wallet Extension.
* Connecting to Crypto.com | Wallet Extension.
* Getting a user to sign, and optionally, send, a transaction to the Aptos blockchain.
* Getting a user to sign a message.
* Handling event updates from the wallet.
* Error messages.

# Connecting to Crypto.com | Wallet Extension

To use Crypto.com | Wallet Extension with your dApp, your user must first install Crypto.com | Wallet Extension on their Chrome browser. Crypto.com | Wallet Extension Wallet injects an `aptos` object inside the `deficonnect` object of [window](https://developer.mozilla.org/en-US/docs/Web/API/Window) on any web app the user visits.

To check if the user has installed Crypto.com | Wallet Extension, perform the below check:
```javascript
const isInstalled = window.deficonnect.aptos
```