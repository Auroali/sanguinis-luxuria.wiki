# Conversion Transformers
Transformers are Json objects with a `type` field that describes what transformer
to use (see below) and additional fields depending on the type.

## sanguinisluxuria:copy
This transformer copies a specific NBT element from the original entity
to the new entity, if it exists.

- `src`
The path to the NBT element to copy. In the format of `path.to.element`.
- `dst` - optional
The path to insert into. If this is not present, the source path is used.

## sanguinisluxuria:set
This transformer sets an NBT element to the specified value.

- `dst`
The path to insert into. Uses the same format as `src` and `dst` in `sanguinisluxuria:copy`

- `nbt`
An SNBT string

## sanguinisluxuria:conditional
A transformer that only runs the specified transformer if a condition succeeds.

- `condition`
The condition to check (see [[Conversion Conditions]])

- `transformer`
The transformer to run if the condition passes