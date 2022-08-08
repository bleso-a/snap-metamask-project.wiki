## Introduction

This is an application that uses MetaMask Snap to store and manage information about books. The inspiration for this application was the need to manage my physical book library and then add a digital link to stored information.

This application uses MetaMask Snap to store book information, and it presents an opportunity to delete any book item and also delete all the books in the library.

## Requirements

- MetaMask Flask
- Google Chrome
- Yarn
- IDE, e.g. VSCode

## What is MetaMask Snap

You are probably familiar with MetaMask from the cryptocurrency wallet experience that is used to manage assets on the Ethereum blockchain. As a way to extend the basic functionality, MetaMask created a plugin called Snap. It can be used to personalize the wallet experience, and MetaMask built it to be operated in an isolated environment.

Snap can integrate with and extend the functionality of MetaMask using RPC methods and permissions, which we will see in this tutorial. They present a unique opportunity to make JSON-RPC requests of metamask, and websites can use snap to make these requests, thus extending MetaMask support even as an Ethereum Blockchain wallet. 

To develop a snap, you need to install MetaMask Flask - a testing environment for developers where new or suggested features can be implemented before being made available to the general public. MetaMask has provided a [[GitHub template](https://github.com/MetaMask/template-snap)](https://github.com/MetaMask/template-snap) which makes it easy to start building. To learn more about Snap, [[read this documentation](https://docs.metamask.io/guide/snaps-development-guide.html#table-of-contents)](https://docs.metamask.io/guide/snaps-development-guide.html#table-of-contents).
