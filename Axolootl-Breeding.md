# Overview
The Axolootl Breeding Recipe contains information about the offspring that can result from breeding two axolootl variants.

# Usage
Create a JSON file located at `data/[namespace]/axolootl/breeding/[path].json` where `[namespace]:[path]` is the ID of the Axolootl Breeding Recipe. Names must be lowercase and contain no spaces. For readability purposes, please include the names of the two parents in the name of the file.

# Modification
When modifying existing breeding recipes, use [Axolootl Breeding Modifiers](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Breeding-Modifier) instead of replacing the file. This improves compatibility between data packs that want to modify the same recipe.

# Data
* `first` (namespaced ID) _Required_
  * The [Axolootl Variant](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Variant) ID of the first parent. Order does not matter.
* `second` (namespaced ID) _Required_
  * The [Axolootl Variant](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Variant) ID of the second parent. Order does not matter.
* `result` (namespaced ID|[WeightedList](https://github.com/skyjay1/Axolootl/wiki/Resource-Generator#weighted-list) _Required_
  * A single [Axolootl Variant](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Variant) IDs or a weighted list of IDs.

# JSON Format
The following Axolootl Breeding Recipe allows a Lapis axolootl and Netherrack axolootl to breed. The offspring has a 1/4 chance to be a Glowstone axolootl and 3/4 chance to be a Nether Quartz Axolootl.
```
{
  "first": "axolootl:lapis",
  "second": "axolootl:netherrack",
  "result": [
    {
      "data": "axolootl:glowstone",
      "weight": 1
    },
    {
      "data": "axolootl:quartz",
      "weight": 3
    }
  ]
}
```
The following Axolootl Breeding Recipe allows a Copper axolootl and Stone axolootl to breed. The offspring has a 100% chance to be an Iron axolootl.
```
{
  "first": "axolootl:copper",
  "second": "axolootl:stone",
  "result": "axolootl:iron"
}
```