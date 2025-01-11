Custom entity conversion can be created in `data/<namespace>/vampire_conversions`

# Format
```json
{
    "type": "sanguinisluxuria:spawn",
    "conditions": [
        ...
    ],
    "transformers": [
        ...
    ],
    "entity": "minecraft:pig",
    "target": "minecraft:piglin"
}
```
### `type`
The conversion type. Can be either `sanguinisluxuria:spawn`, `sanguinisluxuria:set_vampire`, or `sanguinisluxuria:revert_vampire`. `spawn` will spawn a new entity of type `target` on conversion, applying all transformers; while `revert_vampire` and `set_vampire` are special cases that directly set the vampire component of an entity. They should only really be used with the player.
### `conditions` - optional
An optional list of conditions to apply to this conversion. If any of these fail,
it will be skipped.
### `transformers` - optional
An optional list of transformers. Transformers are run when using the `spawn` conversion type, 
and modify the nbt data of the new entity in some way.
### `entity`
The entity this conversion applies to.
### `target`
The entity this conversion results in.

## Applying Conversions
It is possible for an entity to have multiple valid conversions. When
this is the case, the first conversion to pass all its conditions is applied.

Conversions also support Fabric's Resource Conditions API, and can be conditionally loaded in the same way as recipes.