# Datagen Guide: Programmatic Enchantment Generation

While writing JSON files by hand is perfectly valid, it can quickly become tedious and prone to syntax errors—especially when dealing with deeply nested objects like the Spell Field API. Thankfully, `EnchantmentCore` is built natively on Mojang's serialization framework DataFixerUpper utilizing Codecs. This means every component, effect, and configuration wrapper fully supports Minecraft's Data Generation (Datagen) ecosystem.

Using Datagen allows you to construct your enchantments programmatically in Java. The compiler will catch your errors, you can utilize loops or helper methods to mass-produce enchantments, and the final JSON files are generated perfectly formatted every time.

This guide will walk you through the standard process of generating an enchantment using `EnchantmentCore` features, including how to inject dynamic configuration wrappers.

## Prerequisites

Before beginning, ensure your modding environment (NeoForge or Fabric) is already configured for Data Generation. You should be familiar with creating a `DatapackBuiltinEntriesProvider` (or equivalent registry provider) and bootstrapping registry entries.

You will be doing your work inside a `BootstrapContext<Enchantment>`, which provides the registries and registration methods needed to build enchantments.

## Step 1: Building the Base Enchantment

In vanilla Minecraft, enchantments are constructed using the `Enchantment.Builder`. You define the definition (weight, max level, costs, etc.) and then attach effects. `EnchantmentCore` effects work exactly the same way.

Let's create an "Explosive Strike" enchantment that utilizes `EnchantmentCore`'s custom explosion effect and a polynomial scaling function.

```
import johnsmith.enchantmentcore.enchantment.effect.ExplosionDefinition;
import johnsmith.enchantmentcore.enchantment.effect.ExplosionEffect;
import johnsmith.enchantmentcore.enchantment.value.PolynomialValue;
import johnsmith.enchantmentcore.registry.EnchantmentEffectComponentRegistry;
import net.minecraft.data.worldgen.BootstrapContext;
import net.minecraft.resources.ResourceKey;
import net.minecraft.tags.ItemTags;
import net.minecraft.world.entity.EquipmentSlotGroup;
import net.minecraft.world.item.enchantment.Enchantment;
import net.minecraft.world.item.enchantment.LevelBasedValue;

import java.util.Optional;

public static void bootstrap(BootstrapContext<Enchantment> context) {
    // 1. Define the ResourceKey for your enchantment
    ResourceKey<Enchantment> explosiveStrikeKey = ResourceKey.create(
            Registries.ENCHANTMENT, 
            ResourceLocation.fromNamespaceAndPath("my_mod", "explosive_strike")
    );

    // 2. Build the vanilla definition
    Enchantment.EnchantmentDefinition definition = Enchantment.definition(
            context.lookup(Registries.ITEM).getOrThrow(ItemTags.SWORD_ENCHANTABLE),
            2, // Weight
            5, // Max Level (This will be our fallback value later)
            Enchantment.dynamicCost(10, 5), // Min cost
            Enchantment.dynamicCost(30, 5), // Max cost
            4, // Anvil cost
            EquipmentSlotGroup.MAINHAND
    );

    // 3. Construct an EnchantmentCore LevelBasedValue purely in Java
    // This polynomial curve will dictate our explosion radius: value = 0.0 + (1.5 * (level + 0.0)^1.2)
    LevelBasedValue radiusCurve = new PolynomialValue(1.5f, 1.2f, 0.0f, 0.0f);

    // 4. Construct the custom effect payload
    ExplosionDefinition explosionParams = new ExplosionDefinition(
            radiusCurve, 
            false, // createFire
            true,  // damageEntities
            ExplosionDefinition.ExplosionInteraction.NONE, 
            Optional.empty(), // Immune filter
            Optional.empty(), // Default small particles
            Optional.empty(), // Default large particles
            Optional.empty()  // Default sound
    );

    ExplosionEffect explosionEffect = new ExplosionEffect(LevelBasedValue.constant(1.0f), explosionParams);

    // 5. Build the Enchantment using the Builder
    Enchantment explosiveStrike = Enchantment.enchantment(definition)
            .withEffect(EnchantmentEffectComponentRegistry.EXPLOSION_ENTITY, explosionEffect)
            .build(explosiveStrikeKey.location());
            
    // (Wait before registering! We need to add our configuration wrappers next.)
}

```

## Step 2: Injecting Configuration Wrappers

One of the most powerful features of `EnchantmentCore` is the ability to wrap standard vanilla properties (like `max_level` or `anvil_cost`) with dynamic configurations via `Config Overhauled`.

Because these wrappers are injected directly into the `Enchantment` class via mixins (using the `ConfigurableEnchantmentDefinition` interface), you cannot set them via the `Enchantment.Builder`. Instead, you must cast the built `Enchantment` object and set the wrappers *before* registering it.

When datagenerating, the `Property<?>` portion of the wrapper can be left `null`, as the serialization codec only cares about extracting the `ConfigDescription`. The `fallback` value is automatically extracted from the base `EnchantmentDefinition` you provided in Step 1.

```
import johnsmith.configoverhauled.api.data.ConfigDescription;
import johnsmith.enchantmentcore.api.config.ConfigurableEnchantmentDefinition;
import johnsmith.enchantmentcore.api.config.wrapper.IntPropertyWrapper;

// ... continued from Step 1

// 6. Cast the built enchantment to our injected Duck Interface
if (explosiveStrike instanceof ConfigurableEnchantmentDefinition configurable) {
    
    // Create a ConfigDescription pointing to the desired mod configuration property
    ConfigDescription maxLevelConfig = new ConfigDescription(
            "my_mod", 
            "balance", 
            "enchantments", 
            "explosive_strike_max_level"
    );

    // Wrap it in an IntPropertyWrapper (passing null for the live Property parameter during datagen)
    IntPropertyWrapper maxLevelWrapper = new IntPropertyWrapper(null, maxLevelConfig);

    // Inject the wrapper
    configurable.enchantment_core$setMaxLevelWrapper(maxLevelWrapper);
}

```

During datagen, when `Enchantment.DIRECT_CODEC.encodeStart(...)` is eventually called by the data provider, the custom codec interceptor will notice the presence of `enchantment_core$getMaxLevelWrapper()`. It will pull the `fallback` value (5) from your definition, encode the `ConfigDescription`, and cleanly inject the `{"config": {...}, "fallback": 5}` JSON block into the final output.

## Step 3: Registration

Once your effects are attached and your configuration wrappers are injected into the object, you simply register it with the `BootstrapContext` as you would any vanilla enchantment.

```
    // 7. Register the finalized enchantment to the Datagen context
    context.register(explosiveStrikeKey, explosiveStrike);

```

When you run your `RunData` task, the output JSON will look exactly as if you had written it by hand, complete with your custom logic and the `Config Overhauled` dynamic wrappers!

### Helper Methods

If you are generating many configurable enchantments, it is highly recommended to create a small utility method in your Datagen provider to handle the wrapper injection cleanly:

```
public static Enchantment makeConfigurable(Enchantment enchantment, String modId, String category, String propertyName) {
    if (enchantment instanceof ConfigurableEnchantmentDefinition configurable) {
        ConfigDescription config = new ConfigDescription(modId, category, "enchantment_max_levels", propertyName);
        configurable.enchantment_core$setMaxLevelWrapper(new IntPropertyWrapper(null, config));
    }
    return enchantment;
}

// Usage:
// context.register(key, makeConfigurable(myEnchant, "my_mod", "balance", "sharpness_max"));

```