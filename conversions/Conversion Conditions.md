# Conversion Conditions
Conditions are Json objects with a `type` field that describes what the condition
is (see below) and additional fields depending on the type.

## sanguinisluxuria:context
This condition operates on the ConversionContext of a given conversion. 
At least one of the below fields must be present.

### `conversion` - optional
Can be either `converting` or `deconverting`, and will only pass for conversions
with the specified conversion direction.
### `predicate` - optional
An entity predicate.