Enchantment Core intercepts Minecraft's core Enchantment codec to allow datapack creators to replace static enchantment properties with dynamic, runtime-configurable variables via [Config Overhauled](https://modrinth.com/mod/config-overhauled).

Any supported vanilla property can be replaced with a configuration wrapper object containing a [`ConfigDescription`](https://github.com/JohnSmith474Mods/Config-Overhauled/wiki/API-Reference) and a `fallback` value. If the configuration mod is missing or the property fails to load, the game safely defaults to the `fallback`.

## Supported Properties

The following standard enchantment properties can be converted into dynamic configuration wrappers.

| JSON Key | Target Data Type | Description |
| :--- | :--- | :--- |
| `max_level` | Primitive Integer | Maximum achievable level of the enchantment. |
| `weight` | Primitive Integer | Loot generation weight (rarity). |
| `anvil_cost` | Primitive Integer | Base experience cost multiplier applied in the Anvil. |
| `min_cost` | Cost Object | The minimum enchanting power required to reveal this enchantment. |
| `max_cost` | Cost Object | The maximum enchanting power range. |
| `supported_items` | Item Set | The complete list of items/tags compatible with this enchantment. |
| `primary_items` | Item Set | The primary list of items/tags preferred by the enchanting table. |
| `slots` | Slot List | The valid equipment slots where the enchantment effects operate. |

---

## Primitive Wrappers

Used for `max_level`, `weight`, and `anvil_cost`. 

Instead of defining the value as a raw integer, define it as a JSON object containing the `config` description and the integer `fallback`.

### Schema

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `config` | [`ConfigDescription`](https://github.com/JohnSmith474Mods/Config-Overhauled/wiki/API-Reference) | Yes | - | The target configuration property to read at runtime. |
| `fallback` | `Integer` | Yes | - | The vanilla integer value used if the config is unavailable. |

### Example

**Vanilla Implementation:**
```json
{
  "max_level": 5
}
```

**Configurable Implementation:**
```json
{
  "max_level": {
    "config": {
      "mod_id": "my_mod",
      "category": "balance",
      "group": "enchantments",
      "property": "sharpness_max_level"
    },
    "fallback": 5
  }
}
```

---

## Cost Object Wrappers

Used for `min_cost` and `max_cost`. 

Enchantment costs are objects containing `base` and `per_level_above_first` attributes. You can dynamically configure either or both of these nested attributes using Primitive Wrappers.

### Schema

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `base` | `Integer` OR `Primitive Wrapper` | Yes | - | The baseline cost at level 1. |
| `per_level_above_first`| `Integer` OR `Primitive Wrapper` | Yes | - | The cost added per additional enchantment level. |

### Example

**Vanilla Implementation:**
```json
{
  "min_cost": {
    "base": 1,
    "per_level_above_first": 11
  }
}
```

**Configurable Implementation:**
```json
{
  "min_cost": {
    "base": {
      "config": {
        "mod_id": "my_mod",
        "category": "costs",
        "group": "sharpness",
        "property": "min_cost_base"
      },
      "fallback": 1
    },
    "per_level_above_first": {
      "config": {
        "mod_id": "my_mod",
        "category": "costs",
        "group": "sharpness",
        "property": "min_cost_per_level"
      },
      "fallback": 11
    }
  }
}
```

---

## Item Set Wrappers

Used for `supported_items` and `primary_items`. 

Allows modpack developers to dynamically adjust which items can receive specific enchantments at runtime. The fallback accepts either a single string or an array of strings representing items or item tags.

### Schema

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `config` | [`ConfigDescription`](https://github.com/JohnSmith474Mods/Config-Overhauled/wiki/API-Reference) | Yes | - | The target configuration property to read at runtime. |
| `fallback` | `String` OR `List<String>` | Yes | - | The vanilla item(s) or tag(s) (prefix with `#`) used if the config is unavailable. |

### Example

**Vanilla Implementation:**
```json
{
  "supported_items": "#minecraft:swords"
}
```

**Configurable Implementation:**
```json
{
  "supported_items": {
    "config": {
      "mod_id": "my_mod",
      "category": "equipment",
      "group": "sharpness",
      "property": "supported"
    },
    "fallback": [
      "#minecraft:swords",
      "minecraft:axe"
    ]
  }
}
```

---

## Slot List Wrappers

Used for the `slots` attribute.

Allows dynamic adjustment of which equipment slots an enchantment is considered "active" in (e.g., making a chestplate enchantment work in the leggings slot).

### Schema

| Property | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `config` | [`ConfigDescription`](https://github.com/JohnSmith474Mods/Config-Overhauled/wiki/API-Reference) | Yes | - | The target configuration property to read at runtime. |
| `fallback` | `String` OR `List<String>` | Yes | - | The vanilla equipment slot group(s) (e.g., `mainhand`, `armor`, `any`) used if the config is unavailable. |

### Example

**Vanilla Implementation:**
```json
{
  "slots": [
    "mainhand",
    "offhand"
  ]
}
```

**Configurable Implementation:**
```json
{
  "slots": {
    "config": {
      "mod_id": "my_mod",
      "category": "equipment",
      "group": "sharpness",
      "property": "active_slots"
    },
    "fallback": [
      "mainhand",
      "offhand"
    ]
  }
}
```

## Orphaned Configurations

If a datapack utilizes a configuration wrapper that points to a `mod_id` which is currently unloaded or lacks a registered `ConfigManager` (and no valid fallback mod is available), the system will safely catch and adopt these missing properties to prevent the datapack from failing.

These "orphaned" properties are automatically regenerated and made available within Enchantment Core's own configuration menu. Server operators (permission level 2+) will receive an in-game alert with a warning message when orphans are adopted into the environment.

The adopted configurations can be located and edited under the **Orphans** tab in the Enchantment Core config, mapped using the following structure:

* **Mod ID:** `enchantment_core`
* **Category:** `orphans`
* **Group:** `<original_mod_id>.<original_category>`
* **Property:** `<original_group>.<original_property>`

**Example:**
If the missing configuration wrapper was originally targeted at `example_mod:balance.weapons.damage_multiplier`, Enchantment Core will adopt and expose it as `enchantment_core:orphans.example_mod.balance.weapons.damage_multiplier`.