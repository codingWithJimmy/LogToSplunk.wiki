# Introduction

The instrument represents an item used by an entity.

## Examples ##

```JSON
{
  "enchantments": [
    "DAMAGE_ALL:5",
    "ARROW_KNOCKBACK:2"
  ],
  "item": "DIAMOND_AXE"
}
```

# Entity Objects #

#### enchantments ####

__Required__ | Type: `string[]`

Contains all of the enchantments applied to the instrument at the time of the event. Each enchantments is described by name of the enchantment followed by the level of the enchantment in the following format "enchantment:level".

====

#### item ####

__Required__ | Type: `string`

The name of the instrument used.

====