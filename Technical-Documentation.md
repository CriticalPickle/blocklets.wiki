## Overview 

These technical documents are aimed toward possible higher level, data pack driven modifications to the Blocklets mod. Currently, this only consists of tags and recipes. However, by modifying these tags or recipes, mod functionality can be changed quite significantly.

## Tags

All current tags used for this mod relate to how a Blocklet is interacted with, incubated, or performs its tasks. Reference below for a comprehensive list.

--

### Blocklet Body Whitelist

#### Purpose

This is simply a whitelist for the Blocklet's core, or body. It is hardcoded that all full blocks are valid to use as a Blocklet's core. However, this whitelist has the purpose of adding non-full blocks to the list of valid Blocklet cores, such as chests. This is mainly to accommodate mod blocks that aren't full, but could still be used as a Blocklet's core.

#### Default Values

The one and only entry in values is ``#c:chests``. Therefore, the default file looks like this:
```json
{
  "values": [
    "#c:chests"
  ]
}
```

#### File Path 

Data packs can add to or replace this file using the path of or a similar path to ``./data/blocklets/tags/block/blocklet_body_whitelist.json``.

--

### Blocklet Arms/Legs Whitelist

#### Purpose

These both provide a whitelist for the arms and legs of the Blocklet, respectively. They determine the incubation blocks or materials that are valid for both the arms and legs, when inserting blocks into the chamber.

#### Default Values

The default values for these tags are black concrete, black concrete powder, and black wool.
```json
{
  "values": [
    "minecraft:black_concrete",
    "minecraft:black_concrete_powder",
    "minecraft:black_wool"
  ]
}
```

#### File Path 

Data packs can add to or replace this file using the paths of or similar paths to ``./data/blocklets/tags/block/blocklet_arms_whitelist.json`` and ``./data/blocklets/tags/block/blocklet_legs_whitelist.json``.

--

### Blocklet Eyes Whitelist

This determines the whitelisted blocks for a Blocklet's eyes, regarding incubation. Similarly to the previous tags, this determines the incubation blocks or materials that are valid for the Blocklet's eyes, when inserting blocks into the chamber.

#### Default Values

The default values for this tag are white concrete, white concrete powder, and white wool.
```json
{
  "values": [
    "minecraft:white_concrete",
    "minecraft:white_concrete_powder",
    "minecraft:white_wool"
  ]
}
```

#### File Path 

Data packs can add to or replace this file using the path of or a similar path to ``./data/blocklets/tags/block/blocklet_eyes_whitelist.json``.

--

## More Coming Soon!