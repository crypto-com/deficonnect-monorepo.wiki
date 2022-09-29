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

To use Crypto.com | Wallet Extension with your dApp, your user must first install Crypto.com | Wallet Extension on their Chrome browser. Crypto.com | Wallet Extension injects an `aptos` object inside the `deficonnect` object of [window](https://developer.mozilla.org/en-US/docs/Web/API/Window) on any web app the user visits.

To check if the user has installed Crypto.com | Wallet Extension, perform the below check:
```javascript
const isInstalled = window.deficonnect.aptos
```
If Crypto.com | Wallet Extension is not installed, you can prompt the user to first install Crypto.com | Wallet Extension and provide the below installation instructions. For example, see below:
```javascript
const getWallet = () => {
    if (window.deficonnect && window.deficonnect.aptos) {
        return window.deficonnect.aptos;
    } else {
        window.open('https://crypto.com/defi-wallet#wallet_extension', `_blank`);
    }
}
```
## Installing Crypto.com | Wallet Extension
To install Crypto.com | Wallet Extension on your Chrome browser, you can download it from the [chrome store](https://chrome.google.com/webstore/detail/cryptocom-wallet-extensio/hifafgmccdpekplomjjkcfgodnhcellj).
## Connecting to Crypto.com | Wallet Extension
After confirming that the web app has the `deficonnect.aptos` object, we can connect to Wallet by calling `deficonnect.aptos.connect()`.

When you call `deficonnect.aptos.connect()`, it prompts the user to allow your web app to make additional calls to the Wallet, and obtains from the user basic information like the address and public key. It also exposes a convenience isConnected.

See the example code below:
```javascript
await window.deficonnect.aptos.connect(); // { address: string, publicKey: string }

await window.deficonnect.aptos.isConnected(); // true
```
**NOTE**: After a web application connects to the wallet for the first time, it becomes whitelisted session. Once whitelisted, it's possible for the application to automatically connect to the wallet on subsequent visits or page refreshes.

## Disconnecting Crypto.com | Wallet Extension
When you want the web app to forget about the connection status with the Wallet, you can do this by calling `window.deficonnect.aptos.disconnect()` in your web app. See below:
```javascript
await window.deficonnect.aptos.disconnect()
```
**NOTE**: After disconnecting, the web app must reconnect to the Wallet if user want to make requests again.