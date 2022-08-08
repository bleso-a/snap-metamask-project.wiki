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

To develop a snap, you need to install MetaMask Flask - a testing environment for developers where new or suggested features can be implemented before being made available to the general public. MetaMask has provided a [GitHub Template](https://github.com/MetaMask/template-snap), which makes it easy to start building. To learn more about Snap, [read this documentation](https://docs.metamask.io/guide/snaps-development-guide.html#table-of-contents).

## Let’s Start Building

Now that the introduction is out of the way let’s start building. This tutorial will show how to build a Book Library system to store and manage book information. The way it will work is that this application user will enter information about a particular book; the information includes Title, Author, and International Standard Book Number(ISBN). The application will then show the information in a table below with the other important details - Number of pages, Published Date, and Open Library URL link. Using Open Library API and the ISBN, we will fetch the other details mentioned above.

With MetaMask Snap, we will store and manage the information above using Snap’s restricted method ``snap_manageState`` to manage the state - which is the data we are storing- in a Snap. The delete functionality clears an instance of the data item in the Snap or the whole data. In essence, we are replicating the CRUD operations with MetaMask snap as the persistent storage. 

Understand that this aims to show the core functionality of MetaMask Restricted(`snap_manageState,` `snap_confirm`) methods and permissions. While working on this project, I came up with the sketch below to better understand the functions needed and the Snap restricted method. 

Don’t worry if you don’t understand; I will provide more explanation as you read this tutorial.
