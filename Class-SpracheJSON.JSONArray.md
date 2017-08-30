Lives at [SpracheJSON/SyntaxTree/JSONArray.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/SyntaxTree/JSONArray.cs)

# Summary

Represents a JSON "Array", an indexed collection of `IJSONValue` objects.

## Constructors

| Name | Description |
| --- | --- |
| [`JSONArray()`](https://github.com/IanWold/SpracheJSON/wiki/Constructor-SpracheJSON.JSONArray()) | Initializes a new `JSONArray` with no `Elements`. |
| [`JSONArray(IEnumerable<JSONValue>)`](https://github.com/IanWold/SpracheJSON/wiki/Constructor-SpracheJSON.JSONArray(IEnumerable-IJSONValue-)) | Initializes a new `JSONArray` with the specified `Elements`. |

## Properties

| Name | Description |
| --- | --- |
| [`Elements`](https://github.com/IanWold/SpracheJSON/wiki/Property-SpracheJSON.JSONArray.Elements) | A list of `IJSONValue` objects. |
| [`this[int]`](https://github.com/IanWold/SpracheJSON/wiki/Property-SpracheJSON.JSONArray%5Bint%5D) | Accesses `Elements` by index. |

## Methods

| Name | Description |
| --- | --- |
| [`ToJSON()`](https://github.com/IanWold/SpracheJSON/wiki/Method-SpracheJSON.JSONArray.ToJSON()) | Returns a JSON representation of the object as a string. |