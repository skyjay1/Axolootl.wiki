# Overview
The Axolootl Model Settings are a part of the [Axolootl Variant](https://github.com/skyjay1/Axolootl/wiki/Axolootl-Variant). It contains information about the axolootl model, texture, and colors.

# Data
* `primary_color` (number|string) _Optional_
  * The color of the axolootl body. Accepts a packed integer or hexadecimal format string. Defaults to no color.
* `secondary_color` (number|string) _Optional_
  * The color of the axolootl extremities. Accepts a packed integer or hexadecimal format string. Defaults to no color.
* `texture` (namespaced ID) _Optional_
  * The entity texture location that will not be recolored. The file must be located at `assets/[namespace]/textures/entity/axolootl/[path].png`. _Optional_. Defaults to `axolootl:axolotl_lucy`
* `primary_texture` (namespaced ID) _Optional_
  * The entity texture location to be recolored using the primary color. The file must be located at `assets/[namespace]/textures/entity/axolootl/[path].png`.
* `secondary_texture` (namespaced ID) _Optional_
  * The entity texture location to be recolored using the secondary color. The file must be located at `assets/[namespace]/textures/entity/axolootl/[path].png`.
* `entity` (namespaced ID) _Optional_
  * The ID of the [GeckoLib](https://github.com/bernie-g/geckolib) model file. The file must be located at `assets/[namespace]/geo/entity/axolootl/[path].geo.json`. Defaults to `axolootl:axolootl`
* `animations` (namespaced ID) _Optional_
  * The ID of the [GeckoLib](https://github.com/bernie-g/geckolib) animations file. The file must be located at `assets/[namespace]/animations/entity/axolootl/[path].animation.json`. Defaults to `axolootl:axolootl`. Must contain the following animations:
    * `"animation.axolootl.walk"`
    * `"animation.axolootl.swim"`
    * `"animation.axolootl.idle"`
    * `"animation.axolootl.swim_idle"`
    * `"animation.axolootl.play_dead"`

# JSON Format
```
{
  "primary_color": "fff847", # the primary color
  "secondary_color": "d17800", # the secondary color
  "entity": "axolootl:axolootl", # the GeckoLib .geo.json model file
  "animations": "axolootl:axolootl", # the GeckoLib .animation.json animation file
  "texture": "axolootl:axolootl_base", # the root texture, will not be recolored
  "primary_texture": "axolootl:axolootl_primary", # the texture to recolor using the primary color
  "secondary_texture": "axolootl:axolootl_secondary" # the texture to recolor using the secondary color
}
```