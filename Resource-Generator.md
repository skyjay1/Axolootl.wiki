The Resource Generator contains information about potential loot that can be generated each resource generation cycle. There are several built-in resource generators; see each entry for usage and details.

# Data
The following data is required for all resource generators.
* `type` (namespaced ID)
  * The registry ID of the Resource Generator

# Item Stack
Many Resource Generator JSONs require Item Stacks. In most cases, the entire Item Stack can be defined, or for an Item Stack with one item and no NBT data, the item ID is sufficient.

The following are equivalent:
```
"item": "minecraft:bread"
```
```
"item": {
  "id": "minecraft:bread",
  "Count": 1
}
```

# Weighted List
Many Resource Generator JSONs require weighted lists of varying types. Weighted Lists are a list of Weighted Entry objects. The probability of each entry is `entry weight / total weight`

## Data
* `weight` (number) _Required_
  * The entry weight. Must be greater than `0`.
* `data` (object) _Required_
  * Some object JSON values. For example, an [Item Stack](#item-stack) weighted list requires either the item ID or an object with `id` and `Count`

## JSON Format
```
"weighted_list": [
  {
    "weight": 3, # the weight of the first entry
    "data": "minecraft:bread" # an item stack data entry, for example
  },
  {
    "weight": 1, # the weight of the second entry
    "data": { # an item stack data entry, for example
      "id": "minecraft:bread",
      "Count": 2
    }
  }
]
```
***

# Empty Resource Generator
Generates no items.

## Data
[none]

## JSON Format
```
{
  "type": "axolootl:empty"
}
```

# Reference Resource Generator
References another registered Resource Generator

## Data
* `id` (namespaced ID) _Required_
  * The Resource Generator ID

## JSON Format
```
{
  "type": "axolootl:reference",
  "id": "axolootl:stone"
}
```

# Item Resource Generator
Selects a single Item Stack from a list of one or more Item Stacks.

## Data
* `item` ([Item Stack](#item-stack)|[Weighted List](#weighted-list)) _Required_
  * A single Item Stack or a Weighted List of Item Stacks

## JSON Format
```
{
  "type": "axolootl:item",
  "item": "minecraft:bread"
}
```
```
{
  "type": "axolootl:item"
  "item": [
    {
      "weight": 2,
      "data": "minecraft:bread"
    },
    {
      "weight": 1,
      "data": {
        "id": "minecraft:bread",
        "Count": 2
      }
    }
  ]
}
```

# Item Tag Resource Generator
Selects a single item from an item tag.

## Data
* `tag` (namespaced ID) _Required_
  * The [Item Tag](https://minecraft.fandom.com/wiki/Tag#Item_tags) ID

## JSON Format
```
{
  "type": "axolootl:tag",
  "tag": "forge:rods/wooden"
}
```


# Mob Resource Generator
Rolls an entity death loot table.

## Loot Table Entry
Contains the Loot Table ID and an [Item Stack](#item-stack) to display when summarizing loot drops. This is necessary because loot tables are a "black box" and the result items cannot be known ahead of time.

### Data
The Loot Table Entry can be defined by a single Loot Table ID (which will display a stone sword) or a combination of Loot Table ID and the icon to display.
* `id` (namespaced ID) _Required_
  * The Loot Table ID
* `display` ([Item Stack](#item-stack)) _Optional_

## Data
* `loot_table` ([Loot Table Entry](#loot-table-entry)|[Weighted List](#weighted-list)) _Required_
  * A single Loot Table Entry or a Weighted List of Loot Table Entries

## JSON Format
```
{
  "type": "axolootl:mob",
  "loot_table": "minecraft:entities/creeper"
}
```
```
{
  "type": "axolootl:mob",
  "loot_table": {
    "id": "minecraft:entities/creeper",
    "display": "minecraft:creeper_head"
  }
}
```
```
{
  "type": "axolootl:mob",
  "loot_table": [
    {
      "weight": 3,
      "data": {
        "id": "minecraft:entities/creeper",
        "display": "minecraft:creeper_head"
      }
    },
    {
      "weight": 2,
      "data": "minecraft:entities/sheep/yellow"
    }
  ]
}
```

# Select Resource Generator
Contains a [Weighted List](#weighted-list) of Resource Generator references or definitions. One Resource Generator is chosen at random to generate items.

## Data
* `rolls` (number) _Optional_
  * The number of times to randomly select and apply a resource generator. Defaults to `1`
* `pool` ([Weighted List](#weighted-list)) _Required_
  * A Weighted List of Resource Generator IDs or definitions

## JSON Format
```
{
  "type": "axolootl:select",
  "pool": [
    {
      "weight": 3,
      "data": {
        "type": "axolootl:item",
        "item": "minecraft:bread"
      }
    },
    {
      "weight": 1,
      "data": {
        "type": "axolootl:tag",
        "tag": "minecraft:fishes"
      }
    },
    {
      "weight": 1,
      "data": "axolootl:empty"
    }
  ]
}
```
