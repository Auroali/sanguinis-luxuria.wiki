# Blood Drain Effects
Custom blood drain effects can be specified under `data/<namespace>/blood_drain_effects`.
# Format

```json
{
  "effects": [
    {
      "effect": "minecraft:hunger",
      "chance": 0.5,
      "duration": 300
    }
  ],
  "entity": "minecraft:zombie"
}
```
### `effects`
A Json array of blood drain effects.
### `entity`
The target entity. Can be either a direct entity reference or a tag reference.

## Blood Drain Effect Format
### `effect`
The ID of the status effect to apply
### `chance` - optional
A floating point number describing the chance for this effect to be applied, with 0 being 0% and 1 being 100%.
Defaults to 1.
### `duration` - optional
The duration of the effect in ticks, once applied. Defaults to 300.

## Applying effects
When an entity that matches the `entity` field of a blood drain effect has their blood drained,
all effects in the `effects` array will be applied to the drainer. If multiple instances of the same
status effect are specified for the same entity from different blood drain effects, they will be merged
when loaded. 

Blood drain effects also support Fabric's Resource Conditions API, and can be conditionally loaded in the same way as recipes.