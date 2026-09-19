

Manages the registration of custom entity types utilized by the Enchantment Core library[cite: 3].

## Registered Entities

| Field | Identifier | Description |
| :--- | :--- | :--- |
| `SPELL_FIELD_ANCHOR` | `enchantment_core:spell_field_anchor` | Acts as an invisible, marker-based origin point for delayed or persistent spatial spell effects[cite: 3]. Bound to `SpellFieldAnchorEntity` under `MobCategory.MISC`[cite: 3]. Configured with a `0.1F` by `0.1F` bounding box, a 64-block client tracking range, a 1-tick update interval, and disabled natural summoning (`noSummon()`)[cite: 3]. |

## Core Operations

| Method | Description |
| :--- | :--- |
| `register(String name, EntityType<T> entity)` | Helper method to register an entity type into the `BuiltInRegistries.ENTITY_TYPE` registry[cite: 3]. |
| `initialize()` | Initializes the entity registry during the mod's common setup phase[cite: 3]. |