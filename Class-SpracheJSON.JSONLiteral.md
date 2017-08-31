Lives at [SpracheJSON/SyntaxTree/JSONLiteral.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/SyntaxTree/JSONLiteral.cs)

# Summary

Represents a JSON literal value.

## Constructors

| Name | Description |
| --- | --- |
| [`JSONLiteral(LiteralType)`](https://github.com/IanWold/SpracheJSON/wiki/Constructor-SpracheJSON.JSONLiteral(LiteralType)) | Initializes a new `JSONLiteral` with the specified type and no value. |
| [`JSONLiteral(string, LiteralType)`](https://github.com/IanWold/SpracheJSON/wiki/Constructor-SpracheJSON.JSONLiteral(string,-LiteralType)) | Initializes a new `JSONLiteral` with the specified type and value as a `string`. |

## Properties

| Name | Description |
| --- | --- |
| [`Value`](https://github.com/IanWold/SpracheJSON/wiki/Property-SpracheJSON.JSONLiteral.Value) | The value of the literal as a string. |
| [`ValueType`](https://github.com/IanWold/SpracheJSON/wiki/Property-SpracheJSON.JSONLiteral.ValueType) | The JSON type of the value. |

## Methods

| Name | Description |
| --- | --- |
| [`Get()`](https://github.com/IanWold/SpracheJSON/wiki/Method-SpracheJSON.JSONLiteral.Get()) | Gets the `Value` cast as the C# type corresponding to the `ValueType`. |
| [`ToJSON()`](https://github.com/IanWold/SpracheJSON/wiki/Method-SpracheJSON.JSONLiteral.ToJSON()) | Returns a JSON representation of the object as a string. |
| [`ToString()`](https://github.com/IanWold/SpracheJSON/wiki/Method-SpracheJSON.JSONLiteral.ToString()) | Returns `Value`. |