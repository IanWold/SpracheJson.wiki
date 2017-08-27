Lives at [SpracheJSON/SyntaxTree/IJSONValue.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/SyntaxTree/IJSONValue.cs#L15)

Member of [`JSONValue`](https://github.com/IanWold/SpracheJSON/wiki/Interface-SpracheJSON.IJSONValue)

# Summary

Allows indexing for `JSONArray`. Implementations by other SpracheJSON members throws `NotImplementedException`.

```c#
IJSONValue this[int i] { get; set; }
```