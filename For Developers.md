# For Developers
The mod can be added as a dependency with Jitpack
```groovy
repositories {
    maven {
        name = 'Jitpack'
        url = 'https://jitpack.io'
    }
}
// other stuff
dependencies {
    modImplementation "com.github.auroali:sanguinis-luxuria:<version>"
}
```
The version can be either a commit hash or release under releases 
(although i tend to be somewhat forgetful and releases may not be up-to-date)

## Datagen
There are two datagen providers for sanguinisluxuria in the `com.auroali.sanguinisluxuria.datagen.generators`
package; `SanguinisLuxuriaBloodEffectsProvider` and `SanguinisLuxuriaConversionsProvider`.

### Conversions Provider
The conversions provider provides an exporter for use with `ConversionJsonBuilder`, and exports conversion json files

### Blood Effects Provider
The blood effects provider provides an exporter for use with `BloodDrainEffectBuilder`, and exports blood drain effect json files

### Other Datagen Utilities
There is also `BloodCauldronRecipeJsonBuilder`, `BloodCauldronFillRecipeJsonBuilder`, and `RitualRecipeJsonBuilder` for use with the regular recipe provider.