The following documentation outlines the data-driven JSON properties required to configure custom effects within the `EnchantmentCore` library. All scalar properties utilize Minecraft's `LevelBasedValue` system for dynamic evaluation based on enchantment levels.

## Server-Side Entity Effects

### `set_fire_duration`
Calculates and assigns a fire duration to an entity.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `duration` | `LevelBasedValue` | Yes | - | Amount of time (in seconds) the entity is set on fire. |

### `explode`
Spawns an explosion centered on a target entity or at a specific world coordinate.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `chance` | `LevelBasedValue` | No | `1.0` | Probability (0.0 to 1.0) of the explosion triggering. |
| `explosion` | `ExplosionDefinition` | Yes | - | An embedded object defining the physical explosion properties. |

**ExplosionDefinition Properties:**

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `radius` | `LevelBasedValue` | Yes | - | Block radius of the blast calculation. |
| `create_fire` | `Boolean` | No | `false` | Whether the explosion ignites surrounding blocks. |
| `damage_entities` | `Boolean` | No | `true` | Whether the explosion inflicts entity damage. |
| `interaction` | `String` | No | `"block"` | Explosion block interaction type (`none`, `block`, `mob`, `tnt`, `trigger`). |
| `immune_filter` | `ContextPredicate` | No | - | Loot context criteria to exclude specific entities from blast damage. |
| `small_particles` | `ParticleOptions`| No | `minecraft:explosion` | Particle rendering definition for the explosion. |
| `large_particles` | `ParticleOptions`| No | `minecraft:explosion_emitter`| Particle rendering definition for large blast radiuses. |
| `sound` | `SoundEvent` | No | `minecraft:entity.generic.explode` | Event ID for the explosion audio. |

### `healing`
Directly modifies entity health or absorption values.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `amount` | `LevelBasedValue` | Yes | - | Total health points restored or absorption granted. |
| `healing_type` | `String` | Yes | - | Mode of healing (`HEALING` or `ABSORPTION`). |
| `max_absorption` | `LevelBasedValue` | No | - | Hard cap limit when using `ABSORPTION`. Will expand max capacity attribute if needed. |

### `drop_item`
Forces the target entity to eject equipped items.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `chance` | `LevelBasedValue` | Yes | - | Probability (0.0 to 1.0) of a successful disarm per trigger. |
| `slots` | `List<String>` | Yes | - | Equipment slots eligible for forced removal. Bypasses curse of binding. |
| `pick_one_randomly` | `Boolean` | No | `false` | If true, selects only one valid item from the specified slots to drop. |

### `invulnerability_frame_modifier`
Adjusts standard damage cooldowns.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `amount` | `LevelBasedValue` | Yes | - | Ticks added to the entity's i-frame cooldown. Evaluated as an integer. |

### `area_gravity_damage`
Generates localized kinetic impulses that pull or push entities while applying damage.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `strength` | `LevelBasedValue` | Yes | - | Velocity strength of the kinetic push (positive) or pull (negative). Features a sigmoid falloff distance scaler. |
| `radius` | `LevelBasedValue` | Yes | - | Evaluation radius constructing the Area of Effect volume. |
| `damage` | `LevelBasedValue` | Yes | - | Absolute damage applied to entities captured in the Area of Effect. |

### `summon_spell_field_anchor`
Spawns an invisible tracking marker capable of triggering cyclic field evaluations.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `duration` | `LevelBasedValue` | Yes | - | Complete lifespan (in ticks) before the anchor despawns. |
| `tick_rate` | `LevelBasedValue` | No | `1.0` | Evaluation frequency for nested field logic (in ticks). |
| `activation_delay`| `LevelBasedValue` | No | `0.0` | Initial delay period (in ticks) before cycles begin. |
| `active_phase` | `LevelBasedValue` | No | `0.0` | Defines how many ticks the field evaluates before resting (defaults to full duration if `0.0`). |
| `rest_phase` | `LevelBasedValue` | No | `0.0` | Dead-zone duration between active phases. |
| `use_origin` | `Boolean` | No | `false` | If true, anchors to the effect origin coordinates rather than the target entity bounds. |
| `spell_field` | `Object` | Yes | - | Complex embedded spell field topology/execution pipeline. Required dedicated API documentation. |
| `visual_config` | `AnchorVisualObject`| No | - | Overrides invisible parameters to render custom models/textures directly on the anchor. |

**AnchorVisualObject Properties:**

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `texture` | `ResourceLocation` | No | - | Identifier path for custom rendering textures. |
| `model_id` | `ResourceLocation` | No | - | Identifier path for custom loaded geometry. |
| `scale` | `Float` | No | `1.0` | Size scalar for the rendered asset. |
| `frame_count` | `Integer` | No | `1` | Total distinct UV animation frames in texture map. |
| `ticks_per_frame`| `Integer` | No | `1` | Duration to display each frame before advancing. |
| `tint` | `Integer` | No | `0xFFFFFF` | Base RGB overlay map. |

## Item-Based Effect Components
*Note: All items in this category must be wrapped inside a `List<ConditionalEffect<T>>` list.*

### `fluid_fog_density`
Modifies underwater/fluid rendering distances.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `fluids` | `List<Fluid>` | Yes | - | List or tag containing fluids applicable for modified rendering. |
| `fog_start` | `LevelBasedValue` | Yes | - | Absolute shader start distance. |
| `fog_end_multiplier`| `LevelBasedValue`| Yes | - | Scalar applied against total view distance configuring shader end limit. |

### `bow_charge_time`
Overrides draw durations for stringed weapons.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `amount` | `LevelBasedValue` | Yes | - | Absolute time reduction in seconds. Handled via negative injection into maximum draw timers. |

### `projectile_homing`
Executes spatial queries to lock onto entities and calculate course corrections in-flight.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `tracking_strength`| `LevelBasedValue` | Yes | - | Absolute delta-movement adjustment strength toward targeted entity center. |
| `prioritize_head` | `Boolean` | No | `false` | Locks homing vector to entity eye-height tracking rather than feet bounds. |
| `arming_distance` | `LevelBasedValue` | No | `0.0` | Blocks travel distance required before homing evaluations initialize. |
| `min_distance` | `LevelBasedValue` | No | `0.1` | Proximity distance where homing steering halts tracking algorithms. |
| `max_distance` | `LevelBasedValue` | No | `64.0` | Initial targeting evaluation distance threshold. |
| `fov` | `LevelBasedValue` | No | `360.0` | Cone boundary restricting entity acquisition calculations based on original vector angle. |
| `turn_rate` | `LevelBasedValue` | No | `10.0` | Caps maximum angular adjustments allowed per evaluation tick. |

### `projectile_magnetism`
Calculates force vectors applied against external entities dragging them toward the projectile center.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `pull_strength` | `LevelBasedValue` | Yes | - | Base magnetic force value applied as normalized delta-movement towards projectile. |
| `prioritize_head` | `Boolean` | No | `false` | Originates the target point computation toward entity head bounds. |
| `arming_distance` | `LevelBasedValue` | No | `0.0` | Travel distance required to engage magnetism zone. |
| `search_radius` | `LevelBasedValue` | No | `16.0` | Outer bound diameter for applying attractive forces to nearby entities. |

### `projectile_ricochet`
Evaluates reflection angles during solid block collision.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `max_bounces` | `LevelBasedValue` | Yes | - | Hard limit tracking total recursive solid geometry reflections allowed. |
| `velocity_retention`| `LevelBasedValue`| No | `0.8` | Fraction of inbound velocity retained mapped against output reflection vector. |

### `projectile_shrapnel`
Calculates fragmentation spawning when specific impact triggers occur.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `generations` | `LevelBasedValue` | Yes | - | Tracks recursive fragmentations allowed before final projectile deletion. |
| `amount` | `LevelBasedValue` | Yes | - | Direct amount of secondary fragment projectiles spawned on detonation. |
| `spread_degrees` | `LevelBasedValue` | No | `15.0` | Cone angular variance utilized during vector initialization of spawned fragments. |
| `velocity_retention`| `LevelBasedValue`| No | `0.5` | Base velocity conversion metric copied from parent projectile to child. |
| `damage_retention` | `LevelBasedValue` | No | `0.5` | Fractional base damage metric copied from parent projectile to child. |
| `trigger_on_block` | `Boolean` | No | `true` | Shrapnel executes calculation on block strike events. |
| `trigger_on_entity`| `Boolean` | No | `true` | Shrapnel executes calculation on entity strike events. |

### `auto_smelt`
Replaces raw drop output with smelted variants based on runtime recipe scanning.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `additional_tool_usage`|`LevelBasedValue`| No | `0.0` | Subtracts supplementary tool durability to balance free smelting operations. |
| `drop_xp` | `Boolean` | No | `true` | Processes standard block smelting experience drops utilizing accumulated fractions. |

### `experience_yield_multiplier`
Evaluates modification equations altering raw integer experience orb drops.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `multiplier` | `LevelBasedValue` | Yes | - | Constant scaling factor modifying total experience yield computations. |

### `fluid_walker`
Evaluates targeting fields converting non-solid fluids into transient solid blocks underneath entity bounds.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `allowed_fluids` | `List<Fluid>` | Yes | - | List or tag of fluids matching transient replacement criteria. |
| `speed_retention` | `LevelBasedValue` | No | `1.0` | Velocity retention scalar adjusting surface friction rules applied during traversal. |

### `buoyancy`
Modifies internal gravity evaluation arrays for entities fully submerged in specific zones.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `break_speed_multiplier`| `LevelBasedValue`| No | `1.0` | Constant adjusting penalty applied during submerged mining calculations. |

### `bonus_loot`
Calculates auxiliary item generation queries executing during specific interaction scopes.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `chance` | `LevelBasedValue` | Yes | - | Standard probability constraint defining execution validity. |
| `target_blocks` | `List<Block>` | Yes | - | Valid blocks or tags evaluating the bonus loot chance. |
| `reward_items` | `List<Item>` | Yes | - | Direct list of specific item drops appended to extraction payloads. |
| `reward_experience`| `Boolean` | No | `false` | Tracks secondary flag toggling experience drop additions logic. |

### `multi_jump`
Manipulates vertical logic executing mid-air jumping procedures on non-grounded entity ticks.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `jumps` | `EnchantmentValueEffect`| Yes | - | Absolute integer limiting mid-air evaluations available between ground resets. |
| `allow_elytra` | `Boolean` | No | `false` | Maintains multi-jump trigger access during fall flying evaluations. |

### `healing_on_damage_received`
Evaluates final damage numbers applying direct inverse additions to specific health pools.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `multiplier` | `LevelBasedValue` | Yes | - | Float scale evaluating total incoming damage directly back as health points. |
| `healing_type` | `String` | Yes | - | Designates output sink routing (`HEALING` or `ABSORPTION`). |
| `max_absorption` | `LevelBasedValue` | No | - | Caps absorption pool tracking limits during conversion. |

### `climbing`
Evaluates adjacent blocks allowing surface traversal behaviors replacing fall momentum paths.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `speed` | `LevelBasedValue` | No | `1.0` | Adjusts vertical ascent multiplier when calculating delta-movements. |
| `hold_on_crouch` | `Boolean` | No | `false` | Suspends applied gravity vectors when user explicitly sends crouch inputs. |
| `allowed_blocks` | `List<Block>` | No | - | Re-routes default block logic tracking specific blocks or tags valid for wall climbing evaluations. |

### `transparency`
Hooks into rendering events injecting dynamic alpha modification based on target bounds.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `alpha_multiplier` | `LevelBasedValue` | No | `0.0` | Scaling rule calculating model visibility reduction. |
| `detection_mitigation`| `LevelBasedValue`| No | - | Decreases absolute range scaling for mob acquisition computations mimicking stealth. |

### `mining_streak` & `damage_streak`
Implements state-machine data logic tracking consecutive user actions for progressive modification outputs.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `max_streak` | `LevelBasedValue` | Yes | - | Maximum internal counter limit before progressive values halt output modifications. |
| `increment` | `LevelBasedValue` | Yes | - | Direct base addition per successful sequential event. |
| `timeout_ticks` | `Integer` | No | `100` | Defines tracking bounds indicating inactivity wipe events for current counters. |