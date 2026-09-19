

Manages the interception of static `LevelBasedValue` JSON nodes and coordinates their transformation into dynamic configuration-bound structures during the import command phase.

## Interfaces

| Interface | Description |
| :--- | :--- |
| `ValueImporter` | Executes the structural mutation generating the config-bound wrapper block via `importFrom`. |
| `CodecImporter<S, T>` | Executes the DataFixerUpper state transfer populating a dynamically-typed class with standard vanilla configuration properties via `importFrom`. |

## Core Operations

| Method | Description |
| :--- | :--- |
| `register` | Registers a structural wrapper generation routine for a specific JSON type definition. |
| `get` | Retrieves the structural mapping procedure bound to a definition. |
| `bindCodecs` | Binds a generic transformation procedure through the native DataFixerUpper codec evaluation system. |
| `buildConfigObject` | Constructs the required layout definitions for the `"config"` JSON block. |
| `importLevelBasedValue` | Intercepts a JSON element designated for a specific target node and routes its evaluation through the mapped wrapping algorithm. |

## Default Mappings

Initializes with bindings to transform standard vanilla `LevelBasedValue` types into configurable equivalents and perform recursive extraction on nested components:

* `minecraft:constant` -> `enchantment_core:configurable_constant`
* `minecraft:linear` -> `enchantment_core:configurable_linear`
* `minecraft:levels_squared` -> `enchantment_core:configurable_levels_squared`
* `minecraft:clamped` -> `enchantment_core:configurable_clamped`
* `minecraft:fraction` -> Recurses on `numerator` and `denominator`
* `minecraft:lookup` -> Recurses on `fallback`
* `enchantment_core:negate` -> Recurses on `value`
* `enchantment_core:probabilistic` -> Recurses on `chance`