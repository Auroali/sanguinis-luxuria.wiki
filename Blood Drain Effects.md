# Blood Drain Effects
Custom blood drain effects can be specified under `data/<namespace>/blood_drain_effects`.
# Format

```json
{
  "effects": [
    {
      "type": "sanguinisluxuria:status_effect",
      "chance": 0.9,
      "effect": "minecraft:hunger"
    },
    {
      "type": "sanguinisluxuria:status_effect",
      "chance": 0.73,
      "duration": 100,
      "effect": "minecraft:weakness"
    }
  ],
  "entity": "minecraft:zombie"
}
```
- `effects`
A Json array of blood drain effects.
- `entity`
The target entity. Can be either a direct entity reference or a tag reference.

## Blood Drain Effect Format
- `type`
The type of blood drain effect (see below)
### Builtin Types
#### 'sanguinisluxuria:status_effect'
- `chance` - optional
A floating point number describing the chance for this effect to be applied, with 0 being 0% and 1 being 100%.
Defaults to 1.
- `duration` - optional
The duration of the effect in ticks, once applied. Defaults to 300.

#### 'sanguinisluxuria:teleport'
- `chance` - optional
  A floating point number describing the chance for this effect to be applied, with 0 being 0% and 1 being 100%.
  Defaults to 1.
- `range` - optional
  The range of the teleport, in blocks. Must be between 0 and 128
#### 'sanguinisluxuria:ignite'
- `chance` - optional
  A floating point number describing the chance for this effect to be applied, with 0 being 0% and 1 being 100%.
  Defaults to 1.
- `time`
  The time to ignite for, in seconds. Must be between 1 and 4096

## Applying effects
When an entity that matches the `entity` field of a blood drain effect has their blood drained,
all effects in the `effects` array will be applied to the drainer. If multiple instances of the same
status effect are specified for the same entity from different blood drain effects, they will be merged
when loaded. 

Blood drain effects also support Fabric's Resource Conditions API, and can be conditionally loaded in the same way as recipes.