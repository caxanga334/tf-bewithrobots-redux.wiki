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

| name | description | Choices |
| --- | --- | --- |
| class | The robot class | scout, sniper, soldier, demoman, medic, heavy, pyro, spy, engineer |
| name | The robot display name. Show to players on the robot menu and chat. | N/a |
| description | A text printed to the player's chat when they spawn as this robot | N/a |
| type | The robot type (not used by giants) | 0 - Normal, 1 - Small, 2 - Big |
| scale | Overrides the robot size scale | Values between 0.3 and 2.0 |
| health | Overrides the robot health | Any positive number |
| cooldown | Cooldown for using robotmenu again when choosing this robot | N/a |
| fullcritchance | Chance to spawn with 100% crits | Values between 0 and 100 |
| currency | How much money this robot drops when killed | Any positive number or 0 |
| playerattributes | List of TF2 attributes to be added | N/a |
| robotattributes | List of special plugin attributes to be applied on this robot | See Valid attributes table |

Valid attributes table:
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

## Adding weapons

**weapontype**

Valid Weapons: `primaryweapon, secondaryweapon, meleeweapon, pda1weapon, pda2weapon, pda3weapon`

*Notes*: 

* The engineer's destruction PDA and toolbox and the spy disguise Kit are always given and doesn't need to be added to the config.

* You can add weapons to any slots, even cosmetics items. You however cannot use two slots simultaneously.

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

| Name | Description | Choices |
| --- | --- | --- |
| classname | The weapon entity's classname | N/a |
| index | The item definition index | N/a |
| spawnchance | The chance to spawn with this weapon | A number between 0 and 100 |
| attributes | List of TF2 attributes to be applied on this weapon | N/a |

Weapon indexes and classnames can be found on items_game.txt