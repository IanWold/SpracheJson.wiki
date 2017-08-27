Lives at [SpracheJSON/SyntaxTree/JSONObject.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/SyntaxTree/JSONObject.cs)

Implements [`IJSONValue`](https://github.com/IanWold/SpracheJSON/wiki/Interface-SpracheJSON.IJSONValue)

# Summary

Represents a JSON "Object", a dictionary of `IJSONValue` objects.

## Constructors

| Name | Description |
| --- | --- |
| [`JSONObject()`](https://github.com/IanWold/SpracheJSON/wiki/Constructor-SpracheJSON.JSONObject()) | Initializes a new JSONObject with no `Pairs`. |
| [`JSONObject(IEnumerable<KeyValuePair<string, IJSONValue>>)`](https://github.com/IanWold/SpracheJSON/wiki/Constructor-SpracheJSON.JSONObject(IEnumerable-KeyValuePair-string,-JSONValue--)) | Initializes a new JSONObject with the specified `Pairs`. |

## Properties

| Name | Description |
| --- | --- |
| [`Pairs`](https://github.com/IanWold/SpracheJSON/wiki/Property-SpracheJSON.JSONObject.Pairs) | Dictionary of `IJSONValue` objects by key. |
| [`this[string]`](https://github.com/IanWold/SpracheJSON/wiki/Property-SpracheJSON.JSONObject%5Bstring%5D) | Accesses `Pairs` by key. |

## Methods

| Name | Description |
| --- | --- |
| [`ToJSON()`](https://github.com/IanWold/SpracheJSON/wiki/Method-SpracheJSON.JSONObject.ToJSON()) | Returns a JSON representation of the object as a string. |