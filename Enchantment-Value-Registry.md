Registers custom mathematical formula codecs into the vanilla `LevelBasedValue` ecosystem. Allows enchantments to scale variables non-linearly or retrieve externally defined values.

## Core Operations

| Method | Description |
| :--- | :--- |
| `initialize()` | Injects all custom mathematical codecs into the built-in `LevelBasedValue` registry (`BuiltInRegistries.ENCHANTMENT_LEVEL_BASED_VALUE_TYPE`). |
| `register(String, MapCodec)` | Maps a specific map codec implementation to the `LevelBasedValue` registry under the mod's namespace. |

## Registered Value Codecs

| Identifier | Codec Target |
| :--- | :--- |
| `configurable_constant` | `ConfigurableConstantValue.CODEC` |
| `configurable_clamped` | `ConfigurableClampedValue.CODEC` |
| `configurable_diminishing_returns` | `ConfigurableDiminishingReturnsValue.CODEC` |
| `configurable_levels_squared` | `ConfigurableLevelsSquaredValue.CODEC` |
| `configurable_linear` | `ConfigurableLinearValue.CODEC` |
| `configurable_polynomial` | `ConfigurablePolynomialValue.CODEC` |
| `diminishing_returns` | `DiminishingReturnsValue.CODEC` |
| `polynomial` | `PolynomialValue.CODEC` |
| `config_aware` | `ConfigAwareValue.CODEC` |
| `probabilistic` | `ProbabilisticValue.CODEC` |
| `negative` | `NegateValue.CODEC` |