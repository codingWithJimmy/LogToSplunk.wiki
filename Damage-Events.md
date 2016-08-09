
# Introduction

This event represents any event that results in the health of a player or creature to be reduced in nature up to and including death.

## Examples ##

```JSON
{
  "action": "death",
  "attacker": {
    "currentHealth": 20.0,
    "location": {
      "x": 85.93,
      "y": 63.2,
      "z": 517.23
    },
    "maxHealth": 20.0,
    "name": "Player",
    "potions": [],
    "type": "player"
  },
  "category": "damage",
  "gameTime": 52873911,
  "minecraft_server": "SplunkCraft2016",
  "victim": {
    "currentHealth": 0.0,
    "location": {
      "x": 87.06,
      "y": 63.0,
      "z": 517.6
    },
    "maxHealth": 4.0,
    "name": "Chicken",
    "potions": [],
    "type": "creature"
  },
  "weapon": {
    "enchantments": [],
    "item": "DIAMOND_SWORD"
  },
  "world": "SplunkCraftNew"
}
```

# Properties #

#### action ####

__Required__ | Type: `string`

The action performed in the event. Must be one of the following:

* damage
* death

===

#### attacker ####

__Optional__ | Type: [`LivingEntity`](Living-Entity)

The entity responsible for the source of the damage.

===

#### category ####

__Required__ | Type: `string`

The category of the event. Always "damage"

===

#### gameTime ####

__Required__ | Type: `integer`

The absolute in-game time of the event.

===

#### minecraft_server ####

__Required__ | Type: `string`

The name of the Minecraft server as defined in the _LogToSplunk.properties_ file.

===

#### victim ####

__Required__ | Type: [`LivingEntity`](Living-Entity)

The entity receiving the damage.

===

#### weapon ####

__Required__ | Type: [`Instrument`](Instrument)

The instrument used to deal damage.

===

#### world ####

__Required__ | Type: `string`

The Minecraft world in which the damage took place.

===

