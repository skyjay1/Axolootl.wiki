# Overview
Aquarium Modifiers represent one or more blocks and a set of bonuses that are given when the block is inside an aquarium.

# Data
* `translation_key` (string) _Required_
  * TO DO
* `settings` ([Aquarium Modifier Settings](#modifier-settings)) _Required_
  * TO DO
* `dimensions` (number list) _Optional_
  * TO DO
* `block` ([Block Predicate](https://minecraft.fandom.com/wiki/Custom_world_generation/block_predicate)|[Block Predicate](https://minecraft.fandom.com/wiki/Custom_world_generation/block_predicate) List) _Optional_
  * One or more block predicates. Any [Block State](https://minecraft.fandom.com/wiki/Block_states) inside the aquarium that matches the predicate will count as this aquarium modifier. Defaults to `false`
* `condition` ([Aquarium Modifier Condition](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier-Condition)) _Optional_
  * The condition that determines if an aquarium modifier is actively providing bonuses. For example, the `count_capped` condition can be used to ensure that the bonuses provided by a modifier "max out" after placing too many of the same block.

# JSON Format


# Modifier Settings
Contains information about the bonuses provided by the aquarium modifier.

## Data


## JSON Format
