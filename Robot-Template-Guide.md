# How to add robots to BWRR

Robots are stored in config files inside **addons\sourcemod\configs\bwrr**. There are two files, one for normal robots and other for giant robots.

The config file format is:

```
"RobotTemplate"
{
	"class"
	{
		"N"
		{
			"name" "Robot Display Name"
			"robotattributes" "Robot Attributes"
			"cooldown" "sm_robotmenu Cooldown"
			"health" "Robot Health"
			"type" "Robot Type"
			"scale" "Robot Size Scale"
			"description" "Robot Description"
			"playerattributes"
			{
				"tf2 attribute" "value"
			}
			"weapontype"
			{
				"classname" "weapon classname"
				"index" "item definition index"
				"attributes"
				{
					"tf2 attribute" "value"
				}
			}
		}
	}
}
```

## Parameters

**class**

`scout, sniper, soldier, demoman, medic, heavy, pyro, spy, engineer`

**name**

The robot display name, displayed on the robot menu and on chat when players spawns.

**description**

The robot description, printed to chat when players spawns.

**type**

Type is not used by giants.

```
0 - Normal
1 - Small
2 - Big
```

**scale**

Overrides the robot size scale. If scale is not set, the robot will use the default scale of it's type.

Minimum: 0.3 || Maximum: 2.0

**cooldown**

Cooldown in seconds for using sm_robotmenu again when spawning as this robot.

**fullcritchance**

Chance to spawn with always crits. Setting this to 100 is the same as adding the attribute _alwayscrits_.

**currency**

How much currency should the player drop on death. Set to '0' to disable.

**robotattributes**

Special plugin attributes, must be separated by comma.

Valid attributes:
| Name | Description |
| --- | --- |
| alwayscrits | All attacks are critical hits |
| fullcharge | Spawns with full charge (soldier banner, medic ubercharge) |
| infinitecloak | Spies never run out of cloak |
| autodisguise | Spies will be automatically disguised as a random RED player |
| alwaysminicrits | All attacks are mini crits |
| teleporttohint | Engineers will spawn by teleporting into a sentry nest location |
| nobomb | Prevents picking up the bomb |
| noteleexit | Prevents engineers from building teleporters |
| holdfirefullreload | Blocks attack until weapon is fully loaded |
| alwaysfire | Always fire weapons, forces holding mouse1 |
| igniteonhit | Ignite players on hit |
| stunonhit | Stun players on hit |
| bulletimmune | Applies Bullet Immune condition to the player |
| blastimmune | Applies Blast Immune condition to the player |
| fireimmune | Applies Fire Immune condition to the player |
| bonknerf | Removes the Bonk Atomic Punch effect when the player is deploying the bomb |
| destroybuildings | Destroy engineer's buildings on death |

**Deprecated Attributes**

Attributes listed here were removed from the plugin.

| Name | Description | Version |
| --- | --- | --- |
| randomrazorback | 50% chance to spawn with a razorback | 1.1.7 |

**weapontype**

Valid Weapons: `primaryweapon, secondaryweapon, meleeweapon, pda1weapon, pda2weapon, pda3weapon`

*Notes*: The engineer's destruction PDA and toolbox and the spy disguise Kit are always given and doesn't need to be added to the config.

## Adding TF2 attributes to player and weapons

Attributes can be added to both players and weapons. [Attribute list](https://wiki.teamfortress.com/wiki/List_of_item_attributes).

The **playerattributes** contains a list of attributes to be added to the player. 

Example:

```
"playerattributes"
{
	"move speed bonus" "1.2"
}
```

The **attributes** contains a list of attributes to be added to the weapon.

Example:

```
"primaryweapon"
{
	"classname" "tf_weapon_rocketlauncher"
	"index" "18"
	"attributes"
	{
		"damage bonus" "0.85"
	}
}
"secondaryweapon"
{
	"classname" "tf_weapon_buff_item"
	"index" "354"
	"attributes"
	{
		"increase buff duration" "1.5"
	}
}
```

## Weapons

**classname** is the weapon entity's classname

**index** is the item definition index of that weapon.

You can find a list of weapon classname and index [here](https://wiki.alliedmods.net/Team_Fortress_2_Item_Definition_Indexes).

**spawnchance** is the chance for this weapon to spawn. 100 means always spawn (default).