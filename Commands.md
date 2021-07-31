# Player Commands

| Command | Parameters | Description | Default Access Level |
| --- | --- | --- | --- |
| sm_joinred | N/a | Joins the RED team | Public |
| sm_joinblue | N/a | Joins the BLU team | Public |
| sm_joinblu | N/a | Joins the BLU team | Public |
| sm_bwr | N/a | Joins the BLU team | Public |
| sm_bewithrobots | N/a | Joins the BLU team | Public |
| sm_rc | N/a | Changes your current robot to a randomly chosen one | Public |
| sm_robotclass | N/a | Changes your current robot to a randomly chosen one | Public |
| sm_robotinfo | \<class\> \<robot type\> \<ID\> | Shows information about a specific robot | Public |
| sm_rm | N/a | Opens a menu to select a specific robot variant | Public |
| sm_robotmenu | N/a | Opens a menu to select a specific robot variant | Public |
| sm_bwrr_players | N/a | Shows a list of players and their teams | Public |
| sm_waveinfo | N/a | Shows which classes are available for the current wave | Public |
| sm_bossinfo | N/a | Shows information about the current boss | Public |

# Admin Commands

| Command | Parameters | Description | Default Access Level |
| --- | --- | --- | --- |
| sm_bwrr_debug | N/a | Prints some debug information | Root (Z) |
| sm_bwrr_debug_spy | \<index\> | Teleports to a specific spy teleport position | Root (Z) |
| sm_bwrr_debug_spytrace | N/a | Performs and displays the results of a spy teleport LOS check | Root (Z) |
| sm_bwrr_debug_engy | \<index\> | Teleports to a specific engineer teleport position | Root (Z) |
| sm_bwrr_forcebot | \<target\> \<class\> \<robot type\> \<ID\> | Forces the target to spawn as a specific robot | Root (Z) |
| sm_bwrr_forceboss | \<target\> \<boss profile\> | Forces the target to spawn as a specific boss robot | Root (Z) |
| sm_bwrr_move | \<target\> \<Team ID\> | Force move players to a specific team | Ban (D) |
| sm_bwrr_add_cooldown | \<target\> <time in seconds> | Adds join BLU cooldown to the given target | Ban (D) |
| sm_bwrr_editor | N/a | Opens the editor menu | Root (Z) |
| sm_bwrr_reload | N/a | Reloads the map configuration file | Root (Z) |
| sm_bwrr_show_teleport_positions | N/a | Draw a beam on teleport positions near you | Root (Z) |
| sm_bwrr_show_spawn_points | [spawn name] | Draw a beam on spawn points near you | Root (Z) |
| sm_bwrr_tracehull | N/a | Tests for collision in your current position | Root (Z) |

# Notes

## Valid Classes

| Class |
| --- |
| scout |
| soldier |
| pyro |
| demoman |
| heavy |
| engineer |
| medic |
| sniper |
| spy |

## Robot Types

| Type | ID |
| --- | --- |
| Normal | 0 |
| Giant | 1 |

## Team ID

| Team Name | ID |
| --- | --- |
| Spectator | 1 |
| RED | 2 |
| BLU | 3 |

## Parameters

| Type | Required |
| --- | --- |
| \<param\> | Yes |
| [param] | No | 