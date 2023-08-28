# Overview
The Axolootl Breeding Modifier provides a way to modify existing [Axolootl Breeding Recipes](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Breeding) without replacing the file. This allows multiple data packs to add or remove offspring from an existing recipe.

# Usage
Create a JSON file located at `data/[namespace]/axolootl/breeding_modifiers/[path].json` where `[namespace]:[path]` is the ID of the Axolootl Breeding Modifier. Names must be lowercase and contain no spaces. For readability purposes, please include the name of the target [Axolootl Breeding Recipe](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Breeding) in the name of the file.

Axolootl Breeding Modifiers are applied in this order:
1. `PRE` (not implemented)
2. `ADD` (breeding modifiers add entries to existing breeding recipes)
3. `REMOVE` (breeding modifiers remove entries from existing breeding recipes)
4. `POST` (not implemented)

# Data
* `type` (namespaced ID) _Required_
  * The registry ID of the Axolootl Breeding Modifier type
* `target` (namespaced ID) _Required_
  * The ID of the [Axolootl Breeding](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Breeding) to modify

***

# Add Axolootl Breeding Modifier
Injects one or more weighted entries into the result pool for a given [Axolootl Breeding Recipe](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Breeding).

## Data
* `values` (Weighted Entry|[Weighted List](https://github.com/skyjay1/Axolootl/wiki/Resource-Generator#weighted-list)) _Required_
  * A single weighted entry or a list of weighted entries to inject.

## JSON Format
The following Axolootl Breeding Modifier injects Lapis axolootl and Slime axolootl into the breeding recipe at `data/axolootl/axolootl/breeding/basic_and_basic.json`
```
{
  "type": "axolootl:add",
  "target": "axolootl:basic_and_basic",
  "values": [
    {
      "weight": 3,
      "data": "axolootl:lapis"
    },
    {
      "weight": 1,
      "data": "axolootl:slime"
    }
  ]
}
```
The following Axolootl Breeding Modifier injects Obsidian axolootl into the breeding recipe at `data/axolootl/axolootl/breeding/stone_and_bone.json`
```
{
  "type": "axolootl:add",
  "target": "axolootl:stone_and_bone",
  "values": {
    "weight": 2,
    "data": "axolootl:obsidian"
  }
}
```

# Remove Axolootl Breeding Modifier
Removes one or more weighted entries from the result pool for a given [Axolootl Breeding Recipe](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Breeding).

## Data
* `predicate` ([Weighted Entry Predicate](#weighted-entry-predicate)) _Required_
  * Determines which weighted entry or entries to remove

## Weighted Entry Predicate
Matches one or more weighted entries in a weighted list.

### Data
There are two ways to define a Weighted Entry Predicate
1. A string that is compared to the [Axolootl Variant](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Variant) ID
  * The variant wildcard `"[namespace]:*"` matches any variants with the namespace `[namespace]`
  * The namespace wildcard `"*:[variant]"` matches variants with the path `[variant]` in any namespace
  * The wildcard `"*"` or `"*:*"` matches everything
2. A string that follows the rules above and/or an [Int Provider](https://minecraft.fandom.com/wiki/Configured_feature/int_provider) to match the weight
* `variant` (string) _Optional_
  * The variant(s) to match. Defaults to the wildcard `"*"`
* `weight` (number|[Int Provider](https://minecraft.fandom.com/wiki/Configured_feature/int_provider)) _Optional_
  * A `constant`, `uniform`, or other int provider to match the weight of a weighted entry. Only the minimum and maximum values are considered.

## JSON Format
The following Axolootl Breeding Modifier removes the Oak axolootl from the breeding recipe at `data/axolootl/axolootl/breeding/basic_and_basic.json`
```
{
  "type": "axolootl:remove",
  "target": "axolootl:basic_and_basic",
  "predicate": "axolootl:wood/oak"
}
```
The following Axolootl Breeding Modifier removes all axolootls in the `axolootl` namespace and with a weight between `1` and `20` (inclusive) from the breeding recipe at `data/axolootl/axolootl/breeding/dirt_and_dirt.json`
```
{
  "type": "axolootl:remove",
  "target": "axolootl:dirt_and_dirt",
  "predicate": {
    "variant": "axolootl:*",
    "weight": {
      "type": "minecraft:uniform",
      "min_inclusive": 1,
      "max_inclusive": 20
    }
  }
}
```

# Sequence Axolootl Breeding Modifier
Combines the [Add](#add-axolootl-breeding-modifier) and [Remove](#remove-axolootl-breeding-modifier) Breeding Modifiers to modify multiple entries in a given [Axolootl Breeding Recipe](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Breeding).

## Data
* `add` (Weighted Entry|[Weighted List](https://github.com/skyjay1/Axolootl/wiki/Resource-Generator#weighted-list)) _Optional_
  * A single entry or list of weighted entries to inject into the target breeding recipe
* `remove` ([Weighted Entry Predicate](#weighted-entry-predicate)|[Weighted Entry Predicate](#weighted-entry-predicate) List) _Optional_
  * A single predicate or list of predicates to remove entries from the target breeding recipe

## JSON Format
The following Axolootl Breeding Modifier adds Slime axolootl, then removes Zombie axolootl and Creeper axolootl from the breeding recipe at `data/axolootl/axolootl/breeding/bone_and_bone.json`
```
{
  "type": "axolootl:sequence",
  "target": "axolootl:bone_and_bone",
  "add": {
    "weight": 2,
    "data": "axolootl:slime"
  },
  "remove": [
    "axolootl:zombie",
    "axolootl:creeper"
  ]
}
```