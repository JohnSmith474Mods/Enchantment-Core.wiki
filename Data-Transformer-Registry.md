The `DataTransformerRegistry` is the centralized engine that manages the bidirectional transformation of enchantment JSON data. When you run the `/enchantment_core import` or `export` commands, this registry dictates which JSON properties are wrapped dynamically and which are ignored.

If your mod introduces custom enchantment effects containing `LevelBasedValue` parameters, you **must** register those keys here so the import command knows to generate `Config Overhauled` wrappers for them.

## Registering Effect Properties

The most critical function for developers is `registerEffectProperty`. By default, Enchantment Core registers vanilla keys like `amount`, `damage`, and `chance`.

If you create a custom effect with a unique `LevelBasedValue` parameter (e.g., `"lifesteal_ratio": 0.5`), the import command will ignore it unless you explicitly register it.

```java
import johnsmith.enchantmentcore.registry.DataTransformerRegistry;

public class MyMod {
    public static void init() {
        // Tells the DFU parser to evaluate "lifesteal_ratio" and wrap it in a config object
        DataTransformerRegistry.registerEffectProperty("lifesteal_ratio");
        DataTransformerRegistry.registerEffectProperty("bonus_reach");
    }
}
```

## Exclusions

Sometimes you have JSON structures that coincidentally share names with registered effect properties, or complex vanilla effects that crash if forced into dynamic `LevelBasedValue` configurations (e.g., effects utilizing restricted `FloatProvider`s).

### Type Exclusions

Bypass transformation for an entire effect component based on its `type` identifier.

```java
// Prevents any properties inside "minecraft:play_sound" from being dynamically wrapped
DataTransformerRegistry.registerTypeExclusion("minecraft:play_sound");
```

### Structural Exclusions

Bypass transformation for a specific JSON structural node, isolating it during recursive tree traversal.

```java
// Prevents the transformer from entering any "requirements" JSON object arrays
DataTransformerRegistry.registerStructuralExclusion("requirements");
```

## Custom Transformers

For extreme edge-cases where primitive wrapping is insufficient, you can register a custom `Transformer` implementation to execute bespoke JSON mutation logic during the import/export phases.

```java
DataTransformerRegistry.registerTransformer(new DataTransformerRegistry.Transformer() {
    @Override
    public void applyImport(JsonObject root, String targetNamespace, String enchantmentName) {
        // Custom JSON wrapping logic
    }

    @Override
    public void applyExport(JsonObject root) {
        // Custom JSON flattening logic
    }
});
```