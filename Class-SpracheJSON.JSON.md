Lives at [SpracheJSON/JSON.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/JSON.cs)

# Summary

Simplifies access to all static functions of the library in `JSONParse`, `JSONMap`, and `JSONSerialize`.

## Methods

| Name | Description |
| --- | --- |
| [`Map<T>(string)`]() | Parses a JSON string and maps the value onto a new instance of `T`. |
| [`Map<T>(IJSONValue)`]() | Maps an `IJSONValue` onto a new instance of `T`. |
| [`Parse(string)`]() | Parses a JSON string into an `IJSONValue`. |
| [`Write(IJSONValue)`]() | Serializes an `IJSONValue` to JSON as a string. |
| [`Write<T>(T)`]() | Serializes a `T` to JSON as a string. |