The Spell Field API is entirely modular, allowing you to create custom `SpellFieldShape` geometries, `DistanceScalingFunction` mathematics, and operational `SpellFieldEffect`s (Block, Entity, Volume, or Visual).

The `SpellFieldRegistrar` is a specialized registration utility designed to safely bind these components to their internal dispatch codecs while guaranteeing that any dynamic JSON keys they introduce are properly logged with the `DataTransformerRegistry`.

## Registration Usage

Instead of accessing the Vanilla registries directly, you utilize the static helper methods provided by the `SpellFieldRegistrar`. These methods accept a `BiConsumer` allowing you to dictate exactly where the codec maps while the registrar handles the background key extraction.

### Registering Custom Effects

If you write a custom `SpellFieldBlockEffect` (or Entity/Volume/Visual effect), register it using `registerEffects`. 

The registrar automatically detects if your effect defines a `LevelBasedKeyProvider` and pushes the properties to the transformer.

```java
import johnsmith.enchantmentcore.registry.SpellFieldRegistrar;
import johnsmith.enchantmentcore.registry.EnchantmentCoreRegistries;
import net.minecraft.core.Registry;

public class MySpellFieldAddons {
    public static void init() {
        SpellFieldRegistrar.registerEffects((id, codec) -> {
            Registry.register(EnchantmentCoreRegistries.SPELL_FIELD_EFFECTS.get(), id, codec);
        });
        
        // Example logic within the registrar call:
        // registerEffect(registrar, "my_mod:transmute_water", CustomWaterEffect.CODEC, CustomWaterEffect.KEY_PROVIDER);
    }
}
```
*(Note: Because the Spell Field API uses its own custom registries wrapped by EnchantmentCore, you map them using the suppliers found in `EnchantmentCoreRegistries`.)*

### Registering Shapes and Functions

Similarly, you can register custom geometric shapes (e.g., Pyramids, Cylinders) or new mathematical falloff curves:

```java
// Shapes
SpellFieldRegistrar.registerShapes((id, codec) -> {
    Registry.register(EnchantmentCoreRegistries.SPELL_FIELD_SHAPES.get(), id, codec);
});

// Distance Scaling Functions
SpellFieldRegistrar.registerFunctions((id, codec) -> {
    Registry.register(EnchantmentCoreRegistries.DISTANCE_SCALING_FUNCTIONS.get(), id, codec);
});
```

By strictly utilizing the `SpellFieldRegistrar`, your custom Spell Field modules gain the exact same level of data-driven configurability as the core library features.