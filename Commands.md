# Player Commands

**sm_joinred**: Joins RED team.

**sm_joinblue**,**sm_joinblu**,**sm_bwr**,**sm_bewithrobots**: Joins BLU (Robot) team.

**sm_rc**,**sm_robotclass**: Change your robot (random).

This command can only be used inside spawn.

**sm_robotinfo**: Prints information about a specific robot.

_Usage_: sm_robotinfo <class> <type: 0 - normal | 1 - giant> <variant>

**sm_robotmenu**,**sm_rm**: Opens a menu to select a specific robot.

This command has a usage cooldown set by the convar **sm_bwrr_force_delay**.

Wave and player count restrictions are applied to this command. You can't spawn as a robot that doesn't exist the current wave.

You also can't spawn as a giant if there aren't enough players on RED team.

This command can only be used inside spawn.

**sm_bwrr_players**: List players in the server and their team.

**sm_waveinfo**: Shows which classes are available for the current wave.

**sm_bossinfo**: Shows information about the current boss.

# Admin Commands

**sm_bwrr_debug**: Prints some debug information.

Default Access Level: Root (z)

**sm_bwrr_debug_spy**: Debugs spy teleport positions.

_Usage_: sm_bwrr_debug_spy <index>

Default Access Level: Root (z)

**sm_bwrr_debug_spytrace**: Debugs spy teleport LOS check.

_Usage_: sm_bwrr_debug_spytrace

Default Access Level: Root (z)

**sm_bwrr_debug_engy**: Debugs engineer teleport positions.

_Usage_: sm_bwrr_debug_engy <index>

Default Access Level: Root (z)

**sm_bwrr_forcebot**: Forces a specific robot on a player.

_Usage_: sm_bwrr_forcebot <target> <class> <type: 0 normal | 1 giant> <variant id>

Default Access Level: Root (z)

**sm_bwrr_forcebot**: Forces a specific boss on a player.

_Usage_: sm_bwrr_forceboss <target> <boss profile>

Boss profiles are located in **addons/sourcemod/configs/bwrr/bosses/**.

Do **NOT** include the *.cfg* extension.

Default Access Level: Root (z)

**sm_bwrr_move**: Move players to a specific team.

_Usage_: sm_bwrr_move <target> <team: 1 - Spectator, 2 - Red, 3 - Blue>

Default Access Level: Ban (d)

**sm_bwrr_add_cooldown**: Add join BLU cooldown to the specified target.

_Usage_: sm_bwrr_add_cooldown <target> <time in seconds>

Default Access Level: Ban (d)

**sm_bwrr_editor**: Opens the editor menu to add spy and engineers teleport points.

_Usage_: sm_bwrr_editor

Default Access Level: Root (z)

**sm_bwrr_reload**: Reloads the map config file.

_Usage_: sm_bwrr_reload

Default Access Level: Root (z)

**sm_bwrr_show_teleport_positions**: Shows teleport positions near your.

_Usage_: sm_bwrr_show_teleport_positions

Default Access Level: Root (z)

**sm_bwrr_show_spawn_points**: Shows spawn points near your.

_Usage_: sm_bwrr_show_spawn_points [spawn name]

Default Access Level: Root (z)

**sm_bwrr_tracehull**: Tests for collision in your current position.

_Usage_: sm_bwrr_tracehull

Default Access Level: Root (z)

# Notes

**Valid Classes**: scout,soldier,pyro,demoman,heavy,engineer,medic,sniper,spy