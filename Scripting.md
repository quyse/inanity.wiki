## Introduction

Inanity supports only [Lua](http://www.lua.org/) integration for now. Despite that, the *general* meta framework is implemented to allow adding support for other languages easy. There are plans for adding integration with [V8 Javascript Engine](https://code.google.com/p/v8/) and [Python](http://www.python.org/).

## Scripting Concepts

Inanity meta system allows to describe and store information about C++ classes and methods. Using this information, script system can expose these C++ things into script's entities.

So, what can be exposed to metadata? You can define classes with their names and full names (i.e. with namespaces). You can specify optional one constructor for a class. If you do that, instances of the class can be created directly in script. If you don't specify a constructor, instances of the class can't be created in script directly; instead, instances should be created by C++ code and returned back to script.

A class can expose non-static and static methods. Each method exposes its name, and types of arguments. There is no overloading, so all methods of the class should have distinct names.

Arguments of the methods and constructors can use elementary C++ types such as `int`, `double` or `bool`, plus `Inanity::String` and `Inanity::ptr`. `ptr`'s are special, because it's the only way to return an object into a script. All additional references for objects which are sent to a script are correctly counted. Raw pointers are prohibited.

For now there is no support for table-like types (`std::vector` or arrays).