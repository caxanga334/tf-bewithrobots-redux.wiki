# Convars

A config file called *plugin.bwrredux.cfg* will be auto generated in *cfg/sourcemod/*.

* **sm_bwrr_minred**

Defines the minimum amount of players that must be on the RED team in order to join BLU (robot) team. Players in unassigned or spectator teams are ignored.

Default value: 5

Min: 0 - Max: 10

* **sm_bwrr_minred_inprog**

Defines the minimum amount of players that must be on the RED team in order to join BLU team **while the wave is in progress**.

Default value: 7

Min: 0 - Max: 10

* **sm_bwrr_giantchance**

Defines the chance of spawning as a giant robot if applicable. The value is percentage so if this is set to 60, the chance of spawning as a giant will be 60%.

Default Value: 30

Min: 0 - Max: 100

Setting this to 0 will disable giant robots.

* **sm_bwrr_giantminred**

Defines the minimum amount of players that must be on the RED team in order to humans players on the BLU team be able to spawn as a giant robot.

Default Value: 5

Min: 0 - Max: 8

* **sm_bwrr_gatebot_chance**

Defines the chance to spawn as a gatebot on supported map. 0 = Disabled.

Default Value: 25

Min: 0 - Max: 100

* **sm_bwrr_maxblu**

Defines the maximum amount of players that are allowed to join BLU team.

Default Value: 4

Min: 1 - Max: 5

* **sm_bwrr_autoteambalance**

Should the plugin automatically moves players from BLU to RED if the number of RED players drops below the minimum allowed?

Default Value: 1

Min: 0 - Max: 1

* **sm_bwrr_sentry_buster_delay**

Delay in seconds between human sentry buster spawns.

Default Value: 95

Min: 30 - Max: 1200

* **sm_bwrr_sentry_buster_minkills**

Minimum kills any RED sentry gun must have to enable sentry buster spawning.

Default Value: 15

Min: 5 - Max: 50

* **~sm_bwrr_blu_respawn_time~**

~Defines the **maximum** respawn time for human players on the BLU team.~

~Default Value: 15~

~Min: 5 - Max: 30~

**Deprecated**: This convar was removed in version *1.1.2*.

* **sm_bwrr_force_delay**

Base delay for _sm_robotmenu_ usage when spawning as a normal robot.

Default Value: 30

Min: 0 - Max: 600

* **sm_bwrr_force_giant_delay**

Base delay for _sm_robotmenu_ usage when spawning as a giant robot.

Default Value: 60

Min: 0 - Max: 300

* **sm_bwrr_botnormal_file**

Defines the file to load the normal robots template from. The file must be in this directory: **addons/sourcemod/configs/bwrr**

Default Value: robots_normal.cfg

* **sm_bwrr_botgiant_file**

Defines the file to load the giant robots template from. The file must be in this directory: **addons/sourcemod/configs/bwrr**

Default Value: robots_giant.cfg

* **sm_bwrr_limit_classes**

Enable/Disable class restriction on BLU team. **This prevents human players from spawning as a class that is not present in the current wave**.

Default Value: 1

Min: 0 - Max: 1

* **sm_bwrr_antispam**

Enable/Disable anti spam system (cooldown) on the join BLU command.

Default Value: 1

Min: 0 - Max: 1

* **sm_bwrr_wave666_fullcrit_chance**

Chance to spawn with always crits on wave 666 missions.

Default Value: 75

Min: 0 - Max: 100

* **sm_bwrr_blu_spawnprotection_time**

How many seconds of spawn protection human BLU players have.

Default Value: 60

Min: 60 - Max: 300

* **sm_bwrr_fix_spawnroom_holes**

Should the plugin create additional func_respawnroom to fix holes?

Default Value: 1

Min: 0 - Max: 1

* **sm_bwrr_sentry_buster_profiles**

List of sentry buster profiles to be used separated by comma.

* **sm_bwrr_spawn_currency**

Should the plugin spawn currency when human BLU players are killed?

Default Value: 1

Min: 0 - Max: 1

# Overrides

* **bwrr_joinblue**

Players with access to this override will be able to join BLU team.

Default Access: Public

* **bwrr_sentrybuster**

Players with access to this override will be able to spawn as a sentry buster.

Default Access: Public

* **bwrr_ownloadout**

Players with access to this override can spawn as a robot with their own loadout.

Default Access: Public

* **bwrr_boss**

Players with access to this override can spawn as a boss robot.

Default Access: Public

* **bwrr_gatebot**

Players with access to this override can spawn as a gatebot.

Default Access: Public