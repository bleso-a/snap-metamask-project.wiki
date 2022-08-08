## Introduction

This is an application that uses MetaMask Snap to store and manage information about books. The inspiration for this application was the need to manage my physical book library and then add a digital link to stored information.

This application uses MetaMask Snap to store book information, and it presents an opportunity to delete any book item and also delete all the books in the library.

![librarysnap](https://github.com/bleso-a/snap-metamask-project/blob/main/tutorial-assets/Screenshot%202022-08-08%20at%2012.38.29.png)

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

Now that the introduction is out of the way let’s start building. This tutorial will show how to build a Book Library system to store and manage book information. The way it will work is that this application user will enter information about a particular book, including Title, Author, and International Standard Book Number(ISBN). The application will then show the information in a table below with the other important details - Number of pages, Published Date, and Open Library URL link. Using Open Library API and the ISBN, we will fetch the other details mentioned above.

With MetaMask Snap, we will store and manage the information above using Snap’s restricted method ``snap_manageState`` to manage the state - which is the data we are storing- in a Snap. The delete functionality clears an instance of the data item in the Snap or the whole data. In essence, we are replicating the CRUD operations with MetaMask snap as the persistent storage. 

Understand that this aims to show the core functionality of MetaMask Restricted(`snap_manageState,` `snap_confirm`) methods and permissions. While working on this project, I developed the sketch below to better understand the functions needed and the Snap restricted method. 

Don’t worry if you don’t understand; I will provide more explanation as you read this tutorial.


![sketch](https://github.com/bleso-a/snap-metamask-project/blob/main/tutorial-assets/sketch.png)

I will break this tutorial into steps that you will follow and explain important concepts as we build; these steps will also follow the illustration above, so you can revisit the image above. 

## Step 1 - Get Started with Snap Template.

Visit this the https://github.com/MetaMask/template-snap repository, and click on `Use this Template` , and rename the repository. 
After this, clone the repo to your local machine. You will need to remove some MetaMask-specific files by running this command, `./scripts/cleanup.sh`. If the command doesn’t work, run this command - `chmod u+x ./scripts/cleanup.sh` 

Note that - `chmod u+x filepath` grants only the owner(your user) of that file execution permissions.

### Template Structure

Now that you’ve cloned the template to your local machine, you will notice the files and folder structure below. To build this snap, we will be making changes to the `index.html` and `index.js` files. 

```
template-snap/
├─ dist/
│  ├─ bundle.js
├─ package.json
├─ snap.manifest.json
├─ src/
│  ├─ index.js
├─ index.html
├─ ... (other stuff)
```

**Snap’s Manifest File**

`snap.manifest.json` - For MetaMask to execute your snap, a valid `manifest.json` must be located in the root directory. The `manifest`  provides MetaMask with important the Snap. 

For this tutorial, we need to add the MetaMask Snap `Restricted Methods` that we will work with. Note that, If a method is restricted, the caller must have the corresponding permission in order to call it. 

Navigate to `snap.manifest.json`, add "snap_confirm", and "snap_manageState" as shown below. 

```python
"initialPermissions": {
    "snap_confirm": {},
    "snap_manageState": {}
```

What we’ve done is enable the use of these RPC methods. `snap_manageState` will allow us to save and retrieve data in the Snap, and calling the `snap_confirm` method causes a confirmation to be displayed in the MetaMask UI.


