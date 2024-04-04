Every trophy is registered through a json. Here is the base mod's Creeper trophy as an example, with all optional fields added.

```json
{
  "replace": false,
  "entity": "minecraft:creeper",
  "drop_chance": 0.001,
  "scale": 1.0,
  "offset": [
    0.0,
    0.0,
    0.0
  ],
  "rotation": [
    0.0,
    0.0,
    0.0
  ],
  "behavior": {
    "type": "obtrophies:explosion",
    "destructive": false,
    "power": 2.0
  },
  "variants": [
    {
      "powered": false
    },
    {
      "powered": true
    }
  ]
}
```

Each field should be self-explanatory, but if not here's an explanation for each:

- `replace (boolean)`: whether this trophy config should replace another one *(4.1+ only)*
- `entity (string)`: the entity you're making a trophy for.
- `drop_chance (double)`: the chance the entity defined will drop its trophy. This number should be anywhere from 0.0 to
  1.0. Works as a percent. (example: 0.001, the default, is a 0.1% chance. 0.4 would be a 40% chance.)
- `scale (double)`: the scale of the entity on the trophy. I recommended keeping it at 2.0 or below depending on the
  mob's size if you want it to fit, but you can do what you want.
- `offset (double array)`: a 3 number array that defines the x, y, and z offset of a mob on a trophy. *(4.2+ only)*
- `rotation (double array)`: a 3 number array that defines the x, y, and z rotation of a mob on a trophy. *(4.2+ only)*
- `behavior`: defines what the entity does when right-clicked. You can read more about the different behaviors in the mod here: [[Behavior List]]
- `variants`: a list of different "variants" a mob has. There are 2 ways to define variants. More information on how variants are formatted can be found here: [[Creating Trophy Variants]] *(2.0+ only)*

_**Note that all fields except the entity string are optional. This means all you need to set up a trophy is just 3 lines!**_

---

Jsons should be put in `data/modid/trophies`. All trophies will automatically be registered, added to the creative tab, and drop from their respective mobs.

---

### Conditional Trophies

Starting in version 4.0, in 1.20.4 and above, trophies can now use Neoforge's Conditions system. You can read more about it [here](https://docs.neoforged.net/docs/resources/server/conditional/) if you're interested.

Trophy conditions work exactly the same as documented in Neoforge's documentation, meaning you can also utilize moddedconditions!