# Player Commands

**sm_joinred**: Joins RED team.

**sm_joinblue**,**sm_joinblu**,**sm_bwr**,**sm_bewithrobots**: Joins BLU (Robot) team.

**sm_rc**,**sm_robotclass**: Change your robot (random).

This command can only be used inside spawn.

**sm_robotinfo**: Prints information about a specific robot.

_Usage_: sm_robotinfo [class] [type: 0 - normal | 1 - giant] [variant]

~~**sm_setrobot**: Sets your robot.~~

_Usage_: ~~sm_setrobot [class] [type: 0 - normal | 1 - giant] [variant]~~

_Notice:_ Removed in V0.1.10 ( [4bee816](https://github.com/caxanga334/tf-bewithrobots-redux/commit/4bee816ff3e15d6e9c625f7850f16b04b51457e1) )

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

**sm_bwrr_forcebot**: Forces a specific robot on a player.

_Usage_: sm_bwrr_forcebot [target] [class] [type: 0 normal | 1 giant] [variant id]

Default Access Level: Root (z)

**sm_bwrr_move**: Move players to a specific team.

_Usage_: sm_bwrr_move [target] [team: 1 - Spectator, 2 - Red, 3 - Blue]

Default Access Level: Ban (d)

# Notes

**Valid Classes**: scout,soldier,pyro,demoman,heavy,engineer,medic,sniper,spy