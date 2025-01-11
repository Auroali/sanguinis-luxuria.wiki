# Conversion Transformers
Transformers are Json objects with a `type` field that describes what transformer
to use (see below) and additional fields depending on the type.

## sanguinisluxuria:copy
This transformer copies a specific NBT element from the original entity
to the new entity, if it exists.

### `src`
The path to the NBT element to copy. In the format of `path.to.element`.
### `dst` - optional
The path to insert into. If this is not present, the source path is used.

## sanguinisluxuria:set
This transformers sets an NBT element to the specified value.

### `dst`
The path to insert into. Uses the same format as `src` and `dst` in `sanguinisluxuria:copy`

### `nbtType`
The NBT type to use. Can be one of either
- long
- int
- short
- byte
- float
- double
- string
- uuid
- compound
- list
- bytearray
- intarray
- longarray

### `nbtValue`
The value to set the destination to. The exact format depends on the `nbtType` field,
such as all the numeric types requiring a number while more complex types like `list` expect
a Json array.
- `list` - expects a json array of objects with a `nbtType` and `nbtValue` field.
- `compound` - expects a json object with key-value pairs of objects with a `nbtType` and `nbtValue` field. For example:
```json
{
  "nbtType": "compound",
  "nbtValue": {
    "someValue": {
      "nbtType": "int",
      "nbtValue": 5
    },
    "Name": {
      "nbtType": "string",
      "nbtValue": "Example"
    } 
  }
}
```
- `intarray`, `longarray` and `bytearray` - expect a json array of numbers