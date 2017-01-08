Getting started

## 0. Prerequisites

This guide is based on **Meteor 1.4**

This package is designed to work with certain types of projects. Your project should be using and have configured

* Iron Router -``` meteor add iron:router```
* Collection Helpers - ```meteor add dburles:collection-helpers```
* Collection2 - ```meteor add aldeed:collection2```
* An accounts system - e.g. ```meteor add accounts-base accounts-password```
* Roles - ```meteor add alanning:roles```
* Less - ```meteor add less@2.7.5 ```( if having issues add => --allow-incompatible-update )
* Bootstrap 3 - e.g. ```meteor add twbs:bootstrap```
* Fontawesome - e.g. ```meteor add fortawesome:fontawesome```


## 1. Install

Download to your packages directory and run `meteor add yogiben:admin` then go to /admin for the setup wizzard.

## 2. Config

The simplest possible config with one, 'Posts', collection. Create a new file as : `Admin_config.js ` and put it into a folder that work both sides ( server and client ) 

_( usualy /lib/Admin_config.js )_

`AdminConfig = {`
  `collections: {`
    `Posts: {}`
  `}`
`};`

**This config will make the first user admin.**

You can also set the adminEmails property which will will override this.

`AdminConfig = {`
  `name: 'My App',`
  `adminEmails: ['ben@code2create.com'],`
  `collections: {`
    `Posts: {}`
  `},`
`};`