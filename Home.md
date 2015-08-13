# Welcome to the Alice Wiki!

## Overview
Alice (Android Lightweignt Instruments CollEction) is a set of utilities, which may help to write Android applications.

Alice does not require any additional libraries to be downloaded. Just add it as a dependency to your project and it's ready to be used.

## Components
Right now Alice library contains next tools:
* [View Injection](https://github.com/nalivajr/alice/wiki/View-Injection)
* [Adapter Tools](https://github.com/nalivajr/alice/wiki/Alice-Adapter)
* [Simple ORM](https://github.com/nalivajr/alice/wiki/Simple-ORM)

All Alice's tools can be accessed using instances of util classes, which are inside Alice class. 

## Samples
In source code you can find two modules: alice and app. Module alice contains all the code of library. It can be compiled to .aar and used in other applications. Module app contains sample activities, which can help to anderstand how to use Alice.

## News
Version v0.2.0 released

1. The code was moved to by.nalivajr package.
2. Cursor-like logic, which helps to iterate elements in database
3. New cursor based adapter added
4. Async Entity Manager allows to access database in background thread and receive result in callback.
5. New adapters and also a number of utils methods for adapters creation
