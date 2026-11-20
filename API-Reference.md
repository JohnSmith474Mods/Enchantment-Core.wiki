Welcome to the API Reference for Enchantment Core. This section provides comprehensive, technical documentation for the data-driven systems, custom codecs, and strict JSON schemas that power the library.

Whether you are writing raw JSON files by hand or utilizing the Data Generation (Datagen) framework, this reference acts as your definitive guide to the exact parameters, defaults, and functional behaviors of every component in the Enchantment Core ecosystem.

The API Reference is divided into three primary categories:

### [Configurable Enchantments](configurable-enchantments)
Learn how `EnchantmentCore` intercepts Minecraft's standard enchantment codec. This section details the wrapper schemas required to substitute static vanilla properties (such as `max_level`, `weight`, and `anvil_cost`) with dynamic `Config Overhauled` properties, automatic load-time pointer wiring for [Dynamic Descriptions](dynamic-descriptions), and datapack utility commands (`import`, `export`, and `generate_description_keys`).

### [Level Based Values](level-based-values)
Explore the extensive library of custom mathematical formulas and configuration-aware codecs injected into the vanilla `LevelBasedValue` registry. This section covers everything from `polynomial`, `diminishing_returns`, and `pointer` markers for dynamic descriptions to complex `config_aware` delegates that shift their logic based on active runtime states.

### [Effect Components](effect-components)
The core dictionary of operational payloads. This section catalogs the data-driven properties for:
*   **[Server-Side Entity Effects](effect-components#server-side-entity-effects):** Advanced interactions such as targeted explosions, multi-jumps, and damage streaks.
*   **[Item-Based Components](effect-components#item-based-effect-components):** Mechanics governing tool/weapon behaviors like projectile homing, fluid walking, and auto-smelting.
*   **[Standalone & Utility Components](effect-components#standalone--utility-effect-components):** Direct marker and metadata components such as `powder_snow_walkable` and `description_args`.
*   **[The Spell Field API](spell-field):** The highly modular, spatial evaluation engine used to construct complex Area of Effect (AoE) topologies and volumetric spell logic natively in JSON.