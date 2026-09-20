The following JSON schemas define the Spell Field API. All scalar values utilize `LevelBasedValue` unless otherwise specified.

## Core Component Schema

### `spell_field`
Defines the root evaluation pipeline for nested spatial effects.

| Key              | Type                                                  | Required | Default | Description |
|:-----------------|:------------------------------------------------------| :--- | :--- | :--- |
| `volumes`        | `List<`[`SpellFieldVolume`](#spellfieldvolume)`>`     | Yes | - | Array of spatial volumes defining the geometric bounds. |
| `entity_effects` | `List<`[`SpellFieldEntityEffect`](#entity-effects)`>` | No | `[]` | Array of effects executed against entities within the active volumes. |
| `block_effects`  | `List<`[`SpellFieldBlockEffect`](#block-effects)`>`   | No | `[]` | Array of effects executed against blocks within the active volumes. |
| `volume_effects` | `List<`[`SpellFieldVolumeEffect`](#volume-effects)`>` | No | `[]` | Array of effects executed globally per evaluated volume. |
| `visual_effects` | `List<`[`SpellFieldVisualEffect`](#visual-effects)`>` | No | `[]` | Array of visual and particle effects rendered across the volume. |

Codec:
```java
public static final MapCodec<SpellFieldComponent> CODEC = RecordCodecBuilder.mapCodec(instance -> instance.group(
        SpellFieldVolume.CODEC.listOf().fieldOf(VOLUMES).forGetter(SpellFieldComponent::volumes),
        EnchantmentCoreRegistries.getSpellFieldEntityEffectCodec().listOf().optionalFieldOf(ENTITY_EFFECTS, List.of()).forGetter(SpellFieldComponent::entityEffects),
        EnchantmentCoreRegistries.getSpellFieldBlockEffectCodec().listOf().optionalFieldOf(BLOCK_EFFECTS, List.of()).forGetter(SpellFieldComponent::blockEffects),
        EnchantmentCoreRegistries.getSpellFieldVolumeEffectCodec().listOf().optionalFieldOf(VOLUME_EFFECTS, List.of()).forGetter(SpellFieldComponent::volumeEffects),
        EnchantmentCoreRegistries.getSpellFieldVisualEffectCodec().listOf().optionalFieldOf(VISUAL_EFFECTS, List.of()).forGetter(SpellFieldComponent::visualEffects)
).apply(instance, SpellFieldComponent::new));
```

Template:
```json
{
  "effect": {
    "type": "enchantment_core:spell_field",
    "volumes": [],
    "entity_effects": [],
    "block_effects": [],
    "volume_effects": [],
    "visual_effects": []
  }
}
```

### `SpellFieldVolume`
Defines an individual spatial boundary and its topology rules.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `shape` | [`SpellFieldShape`](#spell-field-shapes) | No | - | Geometric shape defining the hard volume bounds. |
| `offset` | [`SpatialVector`](#spatialvector) | No | `(0,0,0)` | Offset vector shifting the volume epicenter relative to the caster. |
| `topology` | [`FieldTopology`](#fieldtopology) | No | - | Mathematical topology defining multiplier falloffs and active boundaries. |

Codec:
```java
public static final Codec<SpellFieldVolume> CODEC = RecordCodecBuilder.create(instance -> instance.group(
        EnchantmentCoreRegistries.getSpellFieldShapeCodec().optionalFieldOf(SHAPE).forGetter(SpellFieldVolume::shape),
        SpatialVector.CODEC.optionalFieldOf(OFFSET).forGetter(SpellFieldVolume::offset),
        FieldTopology.CODEC.optionalFieldOf(TOPOLOGY).forGetter(SpellFieldVolume::topology)
).apply(instance, SpellFieldVolume::new));
```

Template:
```json
{
  "volumes": [{
    "shape": {},
    "offset": {},
    "topology": {}
  }]
}
```

### `FieldTopology`
Calculates field strength multipliers based on distance metrics from the origin.

| Property | Type                                                     | Required | Default | Description |
| :--- |:---------------------------------------------------------| :--- | :--- | :--- |
| `origin_range` | `LevelBasedValue`                                        | Yes | - | Maximum distance evaluated from the epicenter. |
| `axial_range` | `LevelBasedValue`                                        | No | - | Maximum distance evaluated along the designated axis. |
| `radial_range` | `LevelBasedValue`                                        | No | - | Maximum distance evaluated perpendicular to the designated axis. |
| `origin_offset` | [`SpatialVector`](#spatialvector)                        | No | `(0,0,0)` | Local translation shifting the topological center. |
| `axis` | [`SpatialVector`](#spatialvector)                        | No | - | Directional vector establishing the topology orientation. |
| `origin_scaling` | [`DistanceScalingFunction`](#distance-scaling-functions) | No | `constant` | Modifier calculating strength drop-off from the origin point. |
| `axial_scaling` | [`DistanceScalingFunction`](#distance-scaling-functions) | No | `constant` | Modifier calculating strength drop-off along the axis. |
| `radial_scaling` | [`DistanceScalingFunction`](#distance-scaling-functions) | No | `constant` | Modifier calculating strength drop-off radially from the axis. |
| `metric` | [`DistanceMetric`](#distancemetric)                      | No | `euclidean` | Mathematical algorithm evaluating the spatial distances. |

## Common Objects

### `SpatialVector`
Represents a composite spatial translation offset integrating both absolute global coordinates and dynamic local coordinates.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `x` | `LevelBasedValue` | No | `0.0` | Absolute Cartesian offset along the X-axis. |
| `y` | `LevelBasedValue` | No | `0.0` | Absolute Cartesian offset along the Y-axis. |
| `z` | `LevelBasedValue` | No | `0.0` | Absolute Cartesian offset along the Z-axis. |
| `forward` | `LevelBasedValue` | No | `0.0` | Entity-relative longitudinal offset aligned with the caster's line of sight. |
| `up` | `LevelBasedValue` | No | `0.0` | Entity-relative vertical offset aligned with the caster's up vector. |
| `right` | `LevelBasedValue` | No | `0.0` | Entity-relative lateral offset aligned with the caster's horizontal plane. |

### `TopologyEvaluator`
Validates block modifications against topological probability scalars.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `threshold` | `LevelBasedValue` | No | - | Hard threshold requirement. Defaults to probabilistic RNG if absent. |

### `ProbabilityDistribution`
Provides random coordinate sampling within defined volumes.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sampling_attempts` | `Integer` | No | `20` | Maximum iterations executed to find a valid coordinate within the topology. |

### `PotionPayload`
Defines a specific mob effect application.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `effect` | `Holder<MobEffect>` | Yes | - | Registry identifier for the potion effect. |
| `duration_ticks` | `LevelBasedValue` | Yes | - | Lifespan of the applied effect. |
| `amplifier` | `LevelBasedValue` | Yes | - | Strength level of the applied effect. |

---

## Enumerations

### `DistanceMetric`
Defines the mathematical algorithm utilized to calculate spatial distance constraints within a topology.

| Value | Description                                                                                                     |
| :--- |:----------------------------------------------------------------------------------------------------------------|
| `euclidean` | Standard linear distance calculation ([L2 norm](https://en.wikipedia.org/wiki/Euclidean_space#Euclidean_norm)). |
| `manhattan` | Grid-based distance calculation summing the absolute differences of Cartesian coordinates ([L1 norm](https://en.wikipedia.org/wiki/Taxicab_geometry)).        |

### `FieldAxis`
Defines spatial alignment vectors and corresponding impulse calculation vectors based on entity reference frames.

| Value | Description |
| :--- | :--- |
| `vertical` | Aligns with the entity's local vertical orientation (up vector) |
| `longitudinal` | Aligns with the entity's direct line of sight (forward vector). |
| `lateral` | Aligns with the entity's horizontal lateral plane (right vector). |
| `radial` | Aligns with the vector extending outward from the evaluation epicenter toward the target. |
| `azimuthal` | Defines a vector tangent to the radius on the horizontal plane (orbital motion). |
| `nutational` | Defines a vector tangent to the radius on the longitudinal plane (pitching orbit). |
| `torsional` | Defines a vector tangent to the radius on the lateral plane (rolling orbit). |

### `RotationDirection`
Defines the rotational path behavior for orbital motion mechanics.

| Value | Description                                      |
| :--- |:-------------------------------------------------|
| `clockwise` | Forces a strictly clockwise trajectory.          |
| `counter_clockwise` | Forces a strictly counter-clockwise trajectory.  |
| `any` | Allows dynamic assignment of rotation direction. |

---

## Distance Scaling Functions

### `constant`
Returns a fixed multiplier regardless of distance.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `value` | `Float` | No | `1.0` | Absolute multiplier applied to the topology strength. |

### `linear`
Returns a multiplier dropping linearly toward zero at the edge.

Requires no properties.

### `polynomial`
Returns a multiplier scaled by a polynomial curve.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `degree` | `Float` | No | `1.0` | Exponent applied to the normalized distance fraction. |

### `exponential`
Returns an exponentially decaying multiplier.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `decay_rate` | `Float` | Yes | - | Coefficient controlling the exponential decay curve steepness. |

### `logarithmic`
Returns a logarithmic falloff multiplier.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `steepness` | `Float` | No | `1.0` | Multiplier controlling the logarithmic curve compression. |

### `sigmoid`
Returns an S-curve multiplier crossing 50% power at the defined midpoint.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `steepness` | `Float` | No | `1.0` | Multiplier controlling the gradient slope of the S-curve. |
| `midpoint_ratio`| `Float` | No | `1.0` | Fractional coordinate (0.0 to 1.0) defining the 50% power intersection point. |

---

## Spell Field Shapes

### `cube`
Uniform box expanding equally in all axes.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `radius` | `LevelBasedValue` | Yes | - | Extends the bounding box boundaries uniformly in all standard directions. |

### `cuboid`
Box defining explicit bounds per axis.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `x_radius` | `LevelBasedValue` | Yes | - | Extends the bounding box boundaries along the X-axis. |
| `y_radius` | `LevelBasedValue` | Yes | - | Extends the bounding box boundaries along the Y-axis. |
| `z_radius` | `LevelBasedValue` | Yes | - | Extends the bounding box boundaries along the Z-axis. |

### `deep_cuboid`
Box projecting forward along the caster's look direction.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `height_width_radius`| `LevelBasedValue` | Yes | - | Extends boundaries perpendicular to the look vector. |
| `depth_radius` | `LevelBasedValue` | Yes | - | Extends boundaries parallel to the look vector. |

### `wide_cuboid`
Box extending laterally based on the caster's horizontal facing.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `height_depth_radius`| `LevelBasedValue` | Yes | - | Extends boundaries vertically and parallel to the horizontal look vector. |
| `width_radius` | `LevelBasedValue` | Yes | - | Extends boundaries perpendicular to the horizontal look vector. |

---

## Block Effects

### `break_block`
Destroys the targeted block.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `drop_resources` | `Boolean` | No | `true` | Determines whether the broken block drops its item entity equivalent. |
| `evaluator` | [`TopologyEvaluator`](#topologyevaluator) | No | `PROBABILISTIC` | Validates execution against topological probability scalars. |

### `ignite_block`
Spawns a fire block at the target location.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `evaluator` | [`TopologyEvaluator`](#topologyevaluator) | No | `PROBABILISTIC` | Validates execution against topological probability scalars. |

### `place_block`
Places a block permanently.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `block` | `Block` | Yes | - | The registry identifier of the block to place. |
| `require_air` | `Boolean` | No | `true` | Prevents placement if the target block state cannot be replaced. |
| `evaluator` | [`TopologyEvaluator`](#topologyevaluator) | No | `PROBABILISTIC` | Validates execution against topological probability scalars. |

### `place_temporary_block`
Places a block that degrades back to its original state.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `block` | `Block` | Yes | - | The registry identifier of the temporary block. |
| `lifetime` | `LevelBasedValue` | No | `20.0` | Duration in ticks the block remains stable before decay begins. |
| `decay_duration` | `LevelBasedValue` | No | `20.0` | Duration in ticks over which the block decays. |
| `require_air` | `Boolean` | No | `true` | Prevents placement if the target block state cannot be replaced. |
| `restore_previous`| `Boolean` | No | `true` | Restores the exact prior block state upon expiry instead of air. |
| `evaluator` | [`TopologyEvaluator`](#topologyevaluator) | No | `PROBABILISTIC` | Validates execution against topological probability scalars. |

### `temporary_transmute_block`
Converts specific blocks temporarily.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `target_blocks` | `HolderSet<Block>` | No | - | Restricts the effect to specific block identifiers or tags. |
| `replacement_block`| `Block` | Yes | - | The registry identifier of the transmuted state. |
| `lifetime` | `LevelBasedValue` | No | `20.0` | Duration in ticks the transmuted block remains stable. |
| `decay_duration` | `LevelBasedValue` | No | `20.0` | Duration in ticks over which the block reverts to its original state. |
| `evaluator` | [`TopologyEvaluator`](#topologyevaluator) | No | `PROBABILISTIC` | Validates execution against topological probability scalars. |

### `transmute_block`
Converts specific blocks permanently.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `target_blocks` | `HolderSet<Block>` | No | - | Restricts the effect to specific block identifiers or tags. |
| `replacement_block`| `Block` | Yes | - | The registry identifier of the transmuted state. |
| `evaluator` | [`TopologyEvaluator`](#topologyevaluator) | No | `PROBABILISTIC` | Validates execution against topological probability scalars. |

### `burst_block`
Spawns particles centered on the block.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `particle` | `ParticleOptions` | Yes | - | The visual particle type to spawn. |
| `count` | `LevelBasedValue` | Yes | - | The quantity of particles spawned per burst. |
| `speed` | `LevelBasedValue` | Yes | - | The velocity multiplier applied to the spawned particles. |
| `evaluator` | [`TopologyEvaluator`](#topologyevaluator) | No | `PROBABILISTIC` | Validates execution against topological probability scalars. |

### `play_sound_block`
Triggers an audio event at the block coordinates.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sound` | `Holder<SoundEvent>`| Yes | - | The registry identifier for the audio event. |
| `source` | `SoundSource` | No | `players` | The audio channel routing the sound. |
| `volume` | `LevelBasedValue` | No | `1.0` | The amplitude multiplier of the played sound. |
| `pitch` | `LevelBasedValue` | No | `1.0` | The pitch modification applied to the audio event. |

---

## Entity Effects

### `absolute_stasis`
Nullifies delta movement and suspends fall damage.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `air_supply`
Directly adds or subtracts oxygen ticks.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `amount` | `LevelBasedValue` | Yes | - | Total oxygen ticks added or removed from the entity. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `apply_potion`
Afflicts the entity with defined mob effects.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `potion_effects` | `List<`[`PotionPayload`](#potionpayload)`>`| Yes | - | Array defining the registry identifiers, durations, and amplifiers of effects. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `clear_effects`
Subtracts duration from all active mob effects.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `duration_reduction`| `LevelBasedValue` | Yes | - | Absolute tick value removed from the duration of all active effects. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `damage_entity`
Inflicts absolute damage via a specific damage type.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `damage_type` | `ResourceKey` | Yes | - | The registry identifier of the specific damage type to apply. |
| `amount` | `LevelBasedValue` | Yes | - | Total absolute damage points inflicted. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `disarm`
Forces the entity to drop equipped gear.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `drop_chance` | `LevelBasedValue` | Yes | - | Probability threshold of a successful item drop. |
| `slots` | `List<EquipmentSlot>`| Yes | - | Array of valid equipment slots targeted for removal. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `extinguish`
Subtracts duration from active fire ticks.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `tick_reduction` | `LevelBasedValue` | Yes | - | Absolute ticks removed from the entity's active fire timer. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `heal`
Restores raw health points.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `amount` | `LevelBasedValue` | Yes | - | Total absolute health points restored. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `ignite`
Inflicts fire for a specific duration.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `duration_seconds`| `LevelBasedValue` | Yes | - | Sets the target entity on fire for the specified time in seconds. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `impulse`
Applies kinetic velocity along a designated axis.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `strength` | `LevelBasedValue` | Yes | - | Velocity magnitude applied to the entity's delta movement. |
| `direction` | [`FieldAxis`](#fieldaxis) | No | `radial` | Vector logic determining the impulse heading relative to the epicenter. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `orbit`
Locks the entity into a structured gravitational orbit.

| Property | Type                                                     | Required | Default | Description |
| :--- |:---------------------------------------------------------| :--- | :--- | :--- |
| `attraction_strength`| `LevelBasedValue`                                        | Yes | - | Force vector pulling the entity toward the orbital threshold. |
| `orbital_radius` | `LevelBasedValue`                                        | Yes | - | Target distance from the epicenter the entity attempts to maintain. |
| `orbit_velocity` | `LevelBasedValue`                                        | No | `0.2` | Tangential force pushing the entity along the rotation vector. |
| `drag_multiplier` | `LevelBasedValue`                                        | No | `0.8` | Friction parameter dampening the entity's existing momentum. |
| `distance_scaling`| [`DistanceScalingFunction`](#distance-scaling-functions) | No | `constant` | Algorithm determining force falloff based on the distance error to the radius. |
| `axis` | [`FieldAxis`](#fieldaxis)                                | No | - | Geometric plane locking the orbital rotation pattern. Defaults to chaotic spherical if absent. |
| `rotation_direction`| [`RotationDirection`](#rotationdirection)                | No | `any` | Determines whether the orbit flows clockwise, counter-clockwise, or splits based on entity ID. |
| `entity_filter` | `ContextPredicate`                                       | No | - | Evaluates the target entity against loot context parameters. |

### `random_teleport`
Relocates the entity blindly within a radius.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `range` | `LevelBasedValue` | Yes | - | Maximum coordinate distance evaluated for teleportation placement. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `reset_lifetime`
Resets item/experience despawn timers.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `summon_entity`
Spawns a secondary entity at the target's coordinates.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `entity_type` | `EntityType` | Yes | - | The registry identifier of the entity class to spawn. |
| `count` | `LevelBasedValue` | No | `1.0` | Total quantity of entities generated. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `summon_lingering_potion`
Spawns an area effect cloud at the entity.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `potion_effects` | `List<`[`PotionPayload`](#potionpayload)`>`| Yes | - | Array defining the registry identifiers, durations, and amplifiers of effects applied by the cloud. |
| `cloud_radius` | `LevelBasedValue` | Yes | - | Expanding bounds radius of the generated area effect cloud. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `burst_entity`
Emits visual particles from the entity center.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `particle` | `ParticleOptions` | Yes | - | The visual particle type to spawn. |
| `count` | `LevelBasedValue` | Yes | - | The quantity of particles spawned per burst. |
| `speed` | `LevelBasedValue` | Yes | - | The velocity multiplier applied to the spawned particles. |

### `play_sound_entity`
Triggers an audio event tracked to the entity.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sound` | `Holder<SoundEvent>`| Yes | - | The registry identifier for the audio event. |
| `source` | `SoundSource` | No | `players` | The audio channel routing the sound. |
| `volume` | `LevelBasedValue` | No | `1.0` | The amplitude multiplier of the played sound. |
| `pitch` | `LevelBasedValue` | No | `1.0` | The pitch modification applied to the audio event. |

---

## Volume Effects

### `explode`
Computes and spawns an explosion payload at the target.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `explosion` | `ExplosionDefinition`| Yes | - | The internal parameter object tracking damage limits, radius, and block interactions. |
| `count` | `LevelBasedValue` | No | `1.0` | The amount of distinct explosions evaluated. |
| `fuse_ticks` | `LevelBasedValue` | No | `0.0` | Execution delay timer for the blast. |
| `fuse_variance` | `LevelBasedValue` | No | `0.0` | Random temporal variance applied to the fuse. |
| `spatial_delay` | `LevelBasedValue` | No | `0.0` | Temporal delay parameter offset explicitly by the distance from the epicenter. |
| `distribution` | [`ProbabilityDistribution`](#probabilitydistribution)| No | - | Defines randomized spatial sampling bounds. Falls back to uniform distribution if omitted. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `lightning_strike`
Spawns a lightning bolt at the targeted location.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `count` | `LevelBasedValue` | No | `1.0` | Total lightning strikes generated. |
| `delay_ticks` | `LevelBasedValue` | No | `0.0` | Execution delay timer for the strike. |
| `delay_variance` | `LevelBasedValue` | No | `0.0` | Random temporal variance applied to the delay. |
| `visual_only` | `Boolean` | No | `false` | Nullifies block destruction and entity damage outputs from the bolt. |
| `distribution` | [`ProbabilityDistribution`](#probabilitydistribution)| No | - | Defines randomized spatial sampling bounds. Falls back to uniform distribution if omitted. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `surface_hazard`
Spawns a hazard tracking the highest block surface near the target.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `entity_type` | `EntityType` | Yes | - | Registry identifier of the hazard spawned (e.g., Evoker Fangs). |
| `count` | `LevelBasedValue` | No | `1.0` | Total hazards generated per evaluation. |
| `vertical_search`| `LevelBasedValue` | No | `5.0` | Extends the Y-axis validation check bounds tracking viable surface terrain. |
| `distribution` | [`ProbabilityDistribution`](#probabilitydistribution)| No | - | Defines randomized spatial sampling bounds. Falls back to uniform distribution if omitted. |
| `entity_filter` | `ContextPredicate`| No | - | Evaluates the target entity against loot context parameters. |

### `play_sound_volume`
Triggers a global audio event at the volume epicenter.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sound` | `Holder<SoundEvent>`| Yes | - | The registry identifier for the audio event. |
| `source` | `SoundSource` | No | `players` | The audio channel routing the sound. |
| `volume` | `LevelBasedValue` | No | `1.0` | The amplitude multiplier of the played sound. |
| `pitch` | `LevelBasedValue` | No | `1.0` | The pitch modification applied to the audio event. |

---

## Visual Effects

### `ambient_field`
Spawns randomly distributed particles within the volume boundaries.

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `particle` | `ParticleOptions` | Yes | - | The visual particle type to spawn. |
| `count` | `LevelBasedValue` | Yes | - | The quantity of particles spawned. |
| `speed` | `LevelBasedValue` | Yes | - | The scalar applied against random velocity axes per particle. |
| `distribution` | [`ProbabilityDistribution`](#probabilitydistribution)| Yes | - | Configures sampling coordinates utilized by the particle generator. |

### `vector_field`
Spawns particles traversing along explicit topological axes.

| Property | Type                                                  | Required | Default | Description |
| :--- |:------------------------------------------------------| :--- | :--- | :--- |
| `particle` | `ParticleOptions`                                     | Yes | - | The visual particle type to spawn. |
| `count` | `LevelBasedValue`                                     | Yes | - | The quantity of particles spawned. |
| `speed` | `LevelBasedValue`                                     | Yes | - | The magnitude applied to the resolved vector driving the particle. |
| `axis` | [`FieldAxis`](#fieldaxis)                             | No | - | Explicit geometry aligning the particle movement. Falls back to field axes if absent. |
| `distribution` | [`ProbabilityDistribution`](#probabilitydistribution) | Yes | - | Configures sampling coordinates utilized by the particle generator. |