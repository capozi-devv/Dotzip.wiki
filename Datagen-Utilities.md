Dotzip has various classes that house utility methods for Fabric Datagen. These Classes are named as `(DatagenObject)Utils`.

## Configured Features
ConfiguredFeaturesUtils contains only registry methods for simple convinience

```java
public class ConfiguredFeaturesUtils {
     public static RegistryKey<ConfiguredFeature<?, ?>> registerKey(String mod_id, String name) {
        return RegistryKey.of(RegistryKeys.CONFIGURED_FEATURE, new Identifier(mod_id, name));
    }
    public static <FC extends FeatureConfig, F extends Feature<FC>> void register(Registerable<ConfiguredFeature<?, ?>> context, RegistryKey<ConfiguredFeature<?, ?>> key, F feature, FC configuration) {
        context.register(key, new ConfiguredFeature<>(feature, configuration));
    }
}
```