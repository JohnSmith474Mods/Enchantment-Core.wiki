Welcome to the Developer Documentation for Enchantment Core! This chapter is written specifically for modders, datapack creators, and server administrators who want to build custom, data-driven content using the library's advanced features.

Enchantment Core is designed to significantly reduce the friction of creating complex, highly configurable enchantments across multi-loader environments. It provides native integration with `Config Overhauled`, a powerful spatial evaluation engine (the Spell Field API), and extensive Data Generation support.

This chapter covers the following core topics:

### [Config](developer-config)
Learn about the specialized configuration categories designed for developers.
*   **[Debug & Spell Field Renderer](developer-config#debug--spell-field-renderer):** How to enable and customize the in-game visualizer for testing complex spatial topologies and bounding volumes.
*   **[The Orphanage](developer-config#the-orphanage):** Understanding the failsafe mechanism that protects your datapacks from crashing when dynamic configuration dependencies are missing.

### [Data Generation](data-generation)
A comprehensive, step-by-step guide to generating your enchantments programmatically. 
This section covers how to establish a **Single Source of Truth** for a multi-loader workspace (Fabric, Forge, NeoForge), how to structure your enchantment definitions cleanly in Java, and the specific workflow required to inject dynamic `Config Overhauled` wrappers into your generated output.

### [Spell Fields](spell-fields)
The definitive guide to the **Spell Field API**. This system abstracts complex Area of Effect (AoE) logic, spatial mathematics, and multi-target evaluation into a declarative JSON structure. 
Explore how to define spatial [Volumes and Topologies](volumes-&-topologies), and discover the extensive libraries of modular [Entity](entity-effects), [Block](block-effects), [Volume](volume-effects), and [Visual](visual-effects) effects that you can piece together to create anything from simple explosions to localized black holes and healing auras.