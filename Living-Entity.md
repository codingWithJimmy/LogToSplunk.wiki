
# Introduction

The Living Entity object represents any living entity including players.

## Examples ##

```JSON
{
  "currentHealth": 20.0,
  "location": {
    "x": 85.93,
    "y": 63.2,
    "z": 517.23
  },
  "maxHealth": 20.0,
  "name": "User",
  "potions": [
    "SPEED:0",
    "NIGHT_VISION:0"
  ],
  "type": "player"
}
```

# Entity Objects #

#### currentHealth ####

__Required__ | Type: `integer`

The current health value of the entity at the time of the event.

===

#### location ####

__Required__ | Type: [`location`](location.md)

The location of the event.

===

#### maxHealth ####

__Required__ | Type: `string`

The maximum health value of the entity at the time of the event.

===

#### name ####

__Required__ | Type: `string`

The name of the entity.

===

#### potions ####

__Required__ | Type: `string[]`

Contains all of the potions applied to the entity at the time of the event. Each potion is described by name of the potion followed by the level of the potion in the following format "item:level".

====

#### type ####

__Required__ | Type: `string`

====