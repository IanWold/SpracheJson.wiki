Lives at [SpracheJSON/SyntaxTree/JSONObject.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/SyntaxTree/JSONObject.cs)

Inherits [JSONValue]()

# Summary

Represents a JSON "Object", a dictionary of JSONValue objects.

## Constructors

| Name | Description |
| --- | --- |
| [`JSONObject()`]() | Initializes a new JSONObject with no Pairs. |
| [`JSONObject(IEnumerable<KeyValuePair<string, JSONValue>>)`]() | Initializes a new JSONObject with the specified Pairs. |

## Properties

| Name | Description |
| --- | --- |
| [`Pairs`]() | Dictionary of JSONValue objects by key. |
| ['this[string]']() | Accesses Pairs by key. |

## Methods

| Name | Description |
| --- | --- |
| [`ToJSON()`]() | Returns a JSON representation of the object as a string. |