# EnchantmentEffectComponentRegistry

The `EnchantmentEffectComponentRegistry` maps internal component definitions to JSON keys for datapack implementation. It initializes and registers `MapCodec` instances for server-side execution and `DataComponentType` instances for item-bound data into Minecraft's `BuiltInRegistries`. Dynamic `LevelBasedValue` keys are extracted automatically and forwarded to the `DataTransformerRegistry` during initialization.

## Server-Side Entity Effects
Registered under `ENCHANTMENT_ENTITY_EFFECT_TYPE`. These effects execute against entities during specific event triggers.

| Field | JSON Key | Description |
| :--- | :--- | :--- |
| `SET_FIRE_DURATION` | `set_fire_duration` | Calculates and sets custom fire duration on an entity. |
| `EXPLOSION_ENTITY` | `explode` | Spawns an explosion centered on the target entity. |
| `HEALING_ENTITY_EFFECT` | `healing` | Applies direct health or absorption values to an entity. |
| `DROP_ITEM_EFFECT` | `drop_item` | Forces the target entity to drop equipped items. |
| `SPELL_FIELD` | `spell_field` | Evaluates topological shapes to execute nested spatial effects. |
| `INVULNERABILITY_FRAME_MODIFIER_EFFECT` | `invulnerability_frame_modifier` | Modifies the target's invulnerability tick timer. |
| `AREA_GRAVITY_DAMAGE` | `area_gravity_damage` | Applies localized kinetic impulses and damage within a radius. |
| `SUMMON_SPELL_FIELD_ANCHOR` | `summon_spell_field_anchor` | Spawns a persistent marker entity for delayed or cyclical spell execution. |

## Location-Based Effects
Registered under `ENCHANTMENT_LOCATION_BASED_EFFECT_TYPE`. These effects execute against specific world coordinates.

| Field | JSON Key | Description |
| :--- | :--- | :--- |
| `EXPLOSION_LOCATION` | `explode` | Spawns an explosion at the specified block/world coordinate. |

## Item-Based Effect Components
Registered under `ENCHANTMENT_EFFECT_COMPONENT_TYPE`. These components define passive states, attributes, or custom event listeners attached to enchanted items. All components utilize `List<ConditionalEffect<T>>`.

| Field | JSON Key | Context | Description |
| :--- | :--- | :--- | :--- |
| `FLUID_FOG_DENSITY` | `fluid_fog_density` | Entity | Modifies visual fog start/end distances while submerged. |
| `BOW_CHARGE_TIME` | `bow_charge_time` | Entity | Modifies the duration required to fully draw a ranged weapon. |
| `PROJECTILE_VELOCITY` | `projectile_velocity` | Entity | Modifies launch velocity multipliers. |
| `PROJECTILE_DRAG` | `projectile_drag` | Entity | Modifies aerodynamic/hydrodynamic drag applied to projectiles. |
| `ENTITY_DRAG` | `entity_drag` | Entity | Modifies global friction/drag applied to the equipped entity. |
| `PROJECTILE_ACCURACY` | `projectile_accuracy` | Entity | Modifies base inaccuracy/spread values. |
| `GRAVITY_MODIFIER` | `gravity_modifier` | Entity | Modifies vertical gravity acceleration. |
| `PROJECTILE_HOMING` | `projectile_homing` | Entity | Implements target tracking and turn-rate logic for projectiles. |
| `PROJECTILE_RICOCHET` | `projectile_ricochet` | Entity | Implements impact reflection logic and velocity retention. |
| `PROJECTILE_MAGNETIC` | `projectile_magnetism` | Entity | Implements attraction forces drawing projectiles toward targets. |
| `PROJECTILE_SHRAPNEL` | `projectile_shrapnel` | Entity | Implements fragmentation into secondary projectiles upon impact. |
| `AUTO_SMELT` | `auto_smelt` | Block | Replaces block drops with their smelted equivalents. |
| `EXPERIENCE_YIELD_MULTIPLIER` | `experience_yield_multiplier` | Item | Multiplies experience orbs dropped from item actions. |
| `FLUID_WALKER` | `fluid_walker` | Entity | Hardens targeted fluids beneath the entity into temporary blocks. |
| `BUOYANCY` | `buoyancy` | Entity | Nullifies sinking mechanics within specified fluids. |
| `BONUS_LOOT` | `bonus_loot` | Block | Evaluates additional item or experience yields upon block destruction. |
| `POST_MINE` | `post_mine` | Block | Trigger for effects executing after block destruction. |
| `FATAL_DAMAGE` | `fatal_damage` | Entity | Trigger for effects executing when entity health reaches zero. |
| `ON_JUMP` | `on_jump` | Entity | Trigger for effects executing upon entity jump. |
| `SHIELD_BLOCK` | `shield_block` | Entity | Trigger for effects executing upon successful damage negation via shield. |
| `ITEM_USE_START` | `item_use_start` | Entity | Trigger for effects executing when an item use duration begins. |
| `ITEM_USE_TICK` | `item_use_tick` | Entity | Trigger for effects executing continually during active item use. |
| `INVENTORY_TICK` | `inventory_tick` | Entity | Trigger for effects executing periodically while the item remains in inventory. |
| `MULTI_JUMP` | `multi_jump` | Entity | Implements mid-air jump mechanics and maximum jump allowances. |
| `ON_DAMAGE_HEALING` | `healing_on_damage_received` | Damage | Proportional health or absorption restoration scaling with incoming damage. |
| `CLIMBING` | `climbing` | Entity | Implements vertical surface traversal capabilities. |
| `TRANSPARENCY` | `transparency` | Item | Applies alpha multipliers to rendered models for stealth mechanics. |
| `MINING_STREAK` | `mining_streak` | Item | Tracks sequential block destruction for scaling effect values. |
| `DAMAGE_STREAK` | `damage_streak` | Damage | Tracks sequential entity damage for scaling effect values. |

## Runtime Data Components
Registered under `DATA_COMPONENT_TYPE`. These components track persistent floating-point variables on specific item stacks.

| Field | JSON Key | Description |
| :--- | :--- | :--- |
| `STORED_SMELTING_XP` | `stored_smelting_xp` | Accumulates fractional experience points generated by `auto_smelt` interactions until a full integer orb can be dropped. |