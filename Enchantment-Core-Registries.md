

Manages custom dynamic registries required for the modular spell field system[cite: 3]. Initializes registry keys, registers suppliers for custom registries, and caches dispatch codecs for polymorphic serialization and deserialization[cite: 3].

## Registry Keys & Suppliers

Defines the core `ResourceKey` and `Supplier<Registry>` objects for the custom spell field components[cite: 3].

| Component | Resource Key | Supplier |
| :--- | :--- | :--- |
| Distance Scaling Functions | `enchantment_core:distance_scaling_function`[cite: 3] | `DISTANCE_SCALING_FUNCTIONS`[cite: 3] |
| Spell Field Shapes | `enchantment_core:spell_field_shape`[cite: 3] | `SPELL_FIELD_SHAPES`[cite: 3] |
| Spell Field Effects | `enchantment_core:spell_field_effect`[cite: 3] | `SPELL_FIELD_EFFECTS`[cite: 3] |

## Dispatch Codec Getters

Provides cached dispatch codecs to allow polymorphic JSON resolution for the various spell field components[cite: 3]. The effect codecs are strictly typed to reject generic effects that do not implement the required targeting contract[cite: 3].

| Method | Description |
| :--- | :--- |
| `getDistanceScalingFunctionCodec()` | Retrieves the polymorphic codec for mathematical falloff algorithms[cite: 3]. |
| `getSpellFieldShapeCodec()` | Retrieves the polymorphic codec for geometric bounding structures[cite: 3]. |
| `getSpellFieldEntityEffectCodec()` | Filters and retrieves effects implementing the `SpellFieldEntityEffect` contract[cite: 3]. |
| `getSpellFieldBlockEffectCodec()` | Filters and retrieves effects implementing the `SpellFieldBlockEffect` contract[cite: 3]. |
| `getSpellFieldVolumeEffectCodec()` | Filters and retrieves effects implementing the `SpellFieldVolumeEffect` contract[cite: 3]. |
| `getSpellFieldVisualEffectCodec()` | Filters and retrieves effects implementing the `SpellFieldVisualEffect` contract[cite: 3]. |
| `initialize()` | Initializes the custom registries during the mod setup phase[cite: 3]. |