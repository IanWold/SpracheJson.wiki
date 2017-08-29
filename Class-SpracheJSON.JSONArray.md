Lives at [SpracheJSON/SyntaxTree/JSONArray.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/SyntaxTree/JSONArray.cs)

# Summary

Represents a JSON "Array", an indexed collection of `IJSONValue` objects.

## Constructors

| Name | Description |
| --- | --- |
| [`JSONArray()`]() | Initializes a new `JSONArray` with no `Elements`. |
| [`JSONArray(IEnumerable<JSONValue>)`]() | Initializes a new `JSONArray` with the specified `Elements`. |

## Properties

| Name | Description |
| --- | --- |
| [`Elements`]() | A list of `IJSONValue` objects. |
| [`this[int]`]() | Accesses `Elements` by index. |

## Methods

| Name | Description |
| --- | --- |
| [`ToJSON()`]() | Returns a JSON representation of the object as a string. |