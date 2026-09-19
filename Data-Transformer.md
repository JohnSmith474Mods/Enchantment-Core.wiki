The `DataTransformerRegistry` manages the bidirectional transformation of enchantment JSON data. It intercepts static primitive values during import to wrap them in dynamic configuration objects, and strips these wrappers during export to restore the standard JSON architecture.

## Core Operations

| Method | Description |
| :--- | :--- |
| `registerTransformer(Transformer)` | Adds a structural transformer to the execution pipeline. |
| `registerEffectProperty(String)` | Registers a JSON key identifying a node that holds `LevelBasedValue` data for dynamic conversion. |
| `registerTypeExclusion(String)` | Registers an effect type identifier (e.g., `minecraft:play_sound`) to bypass transformation. |
| `registerStructuralExclusion(String)` | Registers a structural JSON node (e.g., `requirements`) to bypass during recursive traversal. |
| `flattenExportedConstants(JsonElement)` | Recursively replaces serialized constant objects with their underlying primitive values. |

## Internal Transformers

The registry initializes with specific transformers targeting standard enchantment JSON structures.

### FieldWrapperTransformer
Handles standard single-node primitive replacements. Wraps the original value in a `fallback` node and injects a dynamic `config` object.
* **Targeted Keys:** `max_level`, `weight`, `anvil_cost`, `supported_items`, `primary_items`, `slots`.

### CostTransformer
Handles composite enchantment cost structures containing nested variables.
* **Targeted Keys:** `min_cost`, `max_cost`.
* **Targeted Sub-Keys:** `base`, `per_level_above_first`.

### EffectsTransformer
Executes recursive evaluation of nested arrays within the `effects` block. Identifies dynamically scalable properties and routes them through the transformation pipeline while respecting type and structural exclusions.

## Default Exclusions

Exclusions isolate transformation logic from independent logic trees containing identical property names, preventing DataFixerUpper crashes when vanilla effects utilize restricted primitives.

* **Type Exclusions:** `minecraft:play_sound`, `minecraft:spawn_particles`
* **Structural Exclusions:** `requirements`