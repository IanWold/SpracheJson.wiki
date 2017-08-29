Welcome to the SpracheJSON wiki!

I'm in the process of documenting this project to:
* Demonstrate that I can; and to
* Document this project

If you can (read: want to) add any information, particularly code examples, to this documentation, that would be neat! Otherwise you'll have to suffer with my MSDN-style description of everything you'd know if you took half an hour to read the code. Ultimately, I hope it'll serve as a suitable reference if you need to check something up real quick.

I've started documenting on 25 Aug 2017, and I don't know when it'll be done.

## Classes

### [/SpracheJSON](https://github.com/IanWold/SpracheJSON/tree/master/SpracheJSON)

| Name | Description |
| --- | --- |
| [`JSON`](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSON) | Provides methods to access all functionalities in the library. |
| [`JSONMap`](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSONMap) | Maps JSON onto objects. |
| [`JSONParser`](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSONParser) | Parses a JSON string into `IJSONValue` objects. |
| [`JSONSerializer`]() | Serializes objects into JSON. |

### [/SpracheJSON/SyntaxTree](https://github.com/IanWold/SpracheJSON/tree/master/SpracheJSON/SyntaxTree)

| Name | Description |
| --- | --- |
| [`JSONArray`]() | Represents a JSON "array". |
| [`JSONLiteral`]() | Represents a JSON "literal". |
| [`JSONObject`](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSONObject) | Represents a JSON "object". |
| [`LiteralType`](https://github.com/IanWold/SpracheJSON/wiki/Enum-LiteralType) | Enum specifies types of JSON literal values. |

## Interfaces

| Name | Description |
| --- | --- |
| [`IJSONValue`](https://github.com/IanWold/SpracheJSON/wiki/Interface-SpracheJSON.IJSONValue) | Interface for JSON language constituents. |