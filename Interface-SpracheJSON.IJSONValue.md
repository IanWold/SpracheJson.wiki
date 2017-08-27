Lives at [SpracheJSON/SyntaxTree/IJSONValue.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/SyntaxTree/IJSONValue.cs)

# Summary

Interface for all JSON language constituents in the syntax tree for the JSON parser.

## Properties

| Name | Description |
| --- | --- |
| [`this[string]`]() | Allows string indexing of `JSONObject`. |
| [`this[int]`]() | Allows indexing of `JSONArray`. |

# Methods

| Name | Description |
| --- | --- |
| [`ToJSON()`]() | Returns a JSON representation of the object as a string. |