# Conversion Conditions
Conditions are Json objects with a `type` field that describes what the condition
is (see below) and additional fields depending on the type.

## sanguinisluxuria:context
This condition operates on the ConversionContext of a given conversion. 
At least one of the below fields must be present.

- `conversion` - optional
Can be either `converting` or `deconverting`, and will only pass for conversions
with the specified conversion direction.

- `predicate` - optional
An entity predicate.

## sanguinisluxura:or
Only succeeds if at least one sub-condition succeeds

- `conditions`
A list of conditions

## sanguinisluxura:and
Only succeeds if all sub-conditions succeed

- `conditions`
A list of conditions

## sanguinisluxuria:vampire
Succeeds if the entity is either currently a vampire or currently not a vampire
- `isVampire`
If the entity needs to be a vampire for this to succeed