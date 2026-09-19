Manages the reverse transformation of dynamic, configurable `LevelBasedValue` objects back into static vanilla JSON representations during the data pack export sequence.

## Interfaces

| Interface | Description |
| :--- | :--- |
| `ValueExporter` | Reverts the configurable JSON object wrapper back into a stripped static primitive or standard schema via `exportFrom`. |
| `CodecExporter<S, T>` | Reconstructs static vanilla instances from parsed dynamic source instances during the DataFixerUpper evaluation stage. |

## Core Operations

| Method | Description |
| :--- | :--- |
| `register` | Registers a structural un-wrapping procedure mapped to a configurable type identifier. |
| `get` | Retrieves the assigned `ValueExporter` for a specific custom format. |
| `bindCodecs` | Constructs a generic exporter by parsing the source JSON through a dynamic codec and encoding the stripped structure back through a vanilla codec. |
| `exportLevelBasedValue` | Evaluates a targeted JSON element and un-wraps its contents into a standard static format, executing recursive extraction on nested components like fractions, lookups, and probabilistic values. |

## Default Mappings

The registry initializes with bindings to reverse the custom mathematical functions back to their vanilla `LevelBasedValue` counterparts where applicable, or strips the `configurable_` prefix from library-specific functions:

*   `enchantment_core:configurable_constant` -> `minecraft:constant`
*   `enchantment_core:configurable_linear` -> `minecraft:linear`
*   `enchantment_core:configurable_levels_squared` -> `minecraft:levels_squared`
*   `enchantment_core:configurable_diminishing_returns` -> `enchantment_core:diminishing_returns`
*   `enchantment_core:configurable_polynomial` -> `enchantment_core:polynomial`
*   `enchantment_core:configurable_clamped` -> `minecraft:clamped`