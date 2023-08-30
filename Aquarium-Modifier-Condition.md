# Overview
Aquarium Modifier Conditions determine when an [Aquarium Modifier](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier) is active. Inactive Aquarium Modifiers do not provide any bonuses and do not count toward mandatory categories.

# Data
The following data is required for all modifier conditions.
* `type` (namespaced ID)
  * The registry ID of the Modifier Condition

***

# True Modifier Condition
This condition always passes.

## Data
[none]

## JSON Format
```
{
  "type": "axolootl:true"
}
```

# False Modifier Condition
This condition never passes.

## Data
[none]

## JSON Format
```
{
  "type": "axolootl:false"
}
```

# Exists Modifier Condition
This condition passes when at least one specified aquarium modifier (excluding this one) is present in the tank.

## Data
* `modifier` (Aquarium Modifier [Holder Set](https://forge.gemwire.uk/wiki/Holders#HolderSets)) _Required_
  * One or more [Aquarium Modifiers](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier) to check if they exist in the tank.
* `active` (true|false) _Optional_
  * Whether to only count modifiers that are currently active. Defaults to _false_.

## JSON Format
The following modifier condition passes when there is at least one `axolootl:bubbler` modifier in the aquarium.
```
{
  "type": "axolootl:exists",
  "modifier": "axolootl:bubbler",
  "active": false
}
```

# Count Modifier Condition
This condition passes when there is a specific number of the specified aquarium modifier(s) (excluding this one) in the tank. When there are too few or too many matching modifiers, all of them become inactive. To allow up to a certain number of aquarium modifiers, use the [Count Capped Modifier Condition](#count-capped-modifier-condition).

## Data
* `modifier` (Aquarium Modifier [Holder Set](https://forge.gemwire.uk/wiki/Holders#HolderSets)) _Required_
  * One or more [Aquarium Modifiers](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier) to check if they exist in the tank.
* `count` (number|[Int Provider](https://minecraft.fandom.com/wiki/Configured_feature/int_provider)) _Required_
  * The number or range of [Aquarium Modifiers](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier) to allow. 
* `active` (true|false) _Optional_
  * Whether to only count modifiers that are currently active. Defaults to _false_.

## JSON Format
The following modifier condition passes when there are between 1 and 5 (inclusive) `axolootl:pump` or `axolootl:powered_pump` active modifiers in the aquarium.
```
{
  "type": "axolootl:count",
  "modifier": [
    "axolootl:pump",
    "axolootl:powered_pump"
  ],
  "count": {
    "type": "minecraft:uniform_int",
    "min_inclusive": 1,
    "max_inclusive": 5
  },
  "active": true
}
```

# Count Capped Modifier Condition
This condition passes when for the first few aquarium modifier(s) (excluding this one) in the tank. When there are too many matching modifiers, the specified number of modifiers remain active while all others become inactive.

## Data
* `modifier` (Aquarium Modifier [Holder Set](https://forge.gemwire.uk/wiki/Holders#HolderSets)) _Required_
  * One or more [Aquarium Modifiers](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier) to check if they exist in the tank.
* `count` (number) _Required_
  * The maximum number of [Aquarium Modifiers](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier) to allow, inclusive. 
* `active` (true|false) _Optional_
  * Whether to only count modifiers that are currently active. Defaults to _false_.

## JSON Format
The following modifier condition passes for the first 10 modifiers in the `axolootl:coral_cluster` tag.
```
{
  "type": "axolootl:count_capped",
  "modifier": "#axolootl:coral_cluster",
  "count": 10
}
```

# Not Modifier Condition
This condition passes when its internal condition does not pass.

## Data
* `child` ([Modifier Condition](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier-Condition)) _Required_
  * The modifier conditions to test.

## JSON Format
The following modifier condition passes when there are not exactly 10 `axolootl:coral_cluster` modifiers.
```
{
  "type": "axolootl:not",
  "child": {
    "type": "axolootl:count",
    "modifier": "axolootl:coral_cluster",
    "count": 10
  }
}
```

# And Modifier Condition
This condition passes when all of its internal conditions pass.

## Data
* `children` ([Modifier Condition](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier-Condition)|[Modifier Condition](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier-Condition) List) _Required_
  * One or more modifier conditions to test.

## JSON Format
The following modifier condition passes when the `axolootl:pump` modifier exists and a random number generator passes with a `50%` chance.
```
{
  "type": "axolootl:and",
  "children": [
    {
      "type": "axolootl:exists",
      "modifier": "axolootl:pump"
    },
    {
      "type": "axolootl:chance",
      "chance": 0.5
    }
  ]
}
```

# Or Modifier Condition
This condition passes when one or more of its internal conditions pass.

## Data
* `children` ([Modifier Condition](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier-Condition)|[Modifier Condition](https://github.com/skyjay1/Axolootl/wiki/Aquarium-Modifier-Condition) List) _Required_
  * One or more modifier conditions to test.

## JSON Format
The following modifier condition passes when either a the block has `10` or more Forge Energy _or_ there is exactly one `axolootl:kelp` modifier.
```
{
  "type": "axolootl:or",
  "children": [
    {
      "type": "axolootl:energy",
      "energy": 10
    },
    {
      "type": "axolootl:count",
      "modifier": "axolootl:kelp",
      "count": 1
    }
  ]
}
```

# Axolootl Count Modifier Condition
This condition passes when there are a specified number of a specified axolootl variant inside the aquarium.

## Data
* `variant` (Axolootl Variant [Holder Set](https://forge.gemwire.uk/wiki/Holders#HolderSets)) _Optional_
  * The [Axolootl Variant(s)](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Variant) to count. If not specified, all axolootl variants are counted.
* `count` (number|[Int Provider](https://minecraft.fandom.com/wiki/Configured_feature/int_provider)) _Required_
  * The number or range of the specified axolootl variant to allow.

## JSON Format
The following modifier condition passes when there are between 3 and 5 (inclusive) `axolootl:stone` axolootls in the aquarium.
```
{
  "type": "axolootl:axolootl_count",
  "variant": "axolootl:stone",
  "count": {
    "type": "minecraft:uniform",
    "min_inclusive": 3,
    "max_inclusive": 5
  }
}
```

