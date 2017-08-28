Lives at [SpracheJSON/SyntaxTree/IJSONValue.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/SyntaxTree/IJSONValue.cs)

# Summary

Interface for all JSON language constituents in the syntax tree for the JSON parser.

## Properties

| Name | Description |
| --- | --- |
| [`this[string]`](https://github.com/IanWold/SpracheJSON/wiki/Property-SpracheJSON.IJSONValue%5Bstring%5D) | Allows string indexing of `JSONObject`. |
| [`this[int]`](https://github.com/IanWold/SpracheJSON/wiki/Property-SpracheJSON.IJSONValue%5Bint%5D) | Allows indexing of `JSONArray`. |

## Methods

| Name | Description |
| --- | --- |
| [`ToJSON()`](https://github.com/IanWold/SpracheJSON/wiki/Method-SpracheJSON.IJSONValue.ToJSON()) | Returns a JSON representation of the object as a string. |