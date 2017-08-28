Lives at [SpracheJSON/JSONMap.cs](https://github.com/IanWold/SpracheJSON/blob/master/SpracheJSON/JSONMap.cs#L132)

Member of [JSONMap](https://github.com/IanWold/SpracheJSON/wiki/Class-SpracheJSON.JSONMap)

# Summary

Maps an IJSONValue object onto a new instance of a specified type. The target type does not need to implement `ISerializable`.

```c#
public static object MapValue(Type T, IJSONValue toMap)
```

## Arguments

| Name | Type | Description |
| --- | --- | --- |
| `T` | `Type` | The type to map onto. |
| `toMap` | `IJSONValue` | The JSON value to map. |