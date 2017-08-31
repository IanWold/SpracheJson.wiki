Welcome to the SpracheJSON Wiki!

Here lives MSDN-style documentation for all the classes and methods and properties and whatnot. In future, I hope to expand the documentation with examples and add a couple tutorials here.

# Getting Started

Getting started with SpracheJSON is very simple. Just get a copy of the library and jump in! Refer to the docs (below) if you have questions about the structures.

## Getting a Copy

### Download & Build

It's all here on GitHub! You'll need Visual Studio (I think any flavor will do?). VS just *works* so you shouldn't need much instruction here. And, if you're using this library, your project is probably in VS to begin with.

That said, if you're feeling up to it, you can use:

### NuGet

Package Manager:

```
Install-Package SpracheJSON -Version 1.0.0
```

.NET CLI:

```
dotnet add package SpracheJSON --version 1.0.0
```

You can visit the page on the [NuGet Gallery](https://www.nuget.org/packages/SpracheJSON/) too.

# Docs

### Classes

| Name | Description |
| --- | --- |
| [`JSON`](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSON) | Provides methods to access all functionalities in the library. |
| [`JSONArray`](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSONArray) | Represents a JSON "array". |
| [`JSONLiteral`](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSONLiteral) | Represents a JSON "literal". |
| [`JSONObject`](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSONObject) | Represents a JSON "object". |
| [`LiteralType`](https://github.com/IanWold/SpracheJSON/wiki/Enum-LiteralType) | Enum specifies types of JSON literal values. |

### Interfaces

| Name | Description |
| --- | --- |
| [`IJSONValue`](https://github.com/IanWold/SpracheJSON/wiki/Interface-SpracheJSON.IJSONValue) | Interface for JSON language constituents. |