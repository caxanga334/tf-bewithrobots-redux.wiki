# Convars

A config file called *plugin.bwrredux.cfg* will be auto generated in *cfg/sourcemod/*.

| Name | Description | Default Value | Min Value | Max Value |
| --- | --- | --- | --- | --- |
| sm_bwrr_antispam | Enables the join BLU cooldown system | 1 | 0 | 1 |
| sm_bwrr_joinblue_cooldown_time | Sets the cooldown for joining BLU team again when a wave is lost | 60 | 15 | 900 |
| sm_bwrr_autoteambalance | Enables the auto team balance system | 1 | 0 | 1 |
| sm_bwrr_blu_spawnprotection_time | How many seconds of spawn protection human BLU players have | 60 | 60 | 300 |
| sm_bwrr_botgiant_file | The file name to load giant robots template from | robots_giant.cfg | N/a | N/a |
| sm_bwrr_botnormal_file | The file name to load normal robots template from | robots_normal.cfg | N/a | N/a |
| sm_bwrr_fix_spawnroom_holes | Should the plugin spawn additional func_respawnroom in spawn points that doesn't have one | 1 | 0 | 1 |
| sm_bwrr_force_delay | Base robot menu usage cooldown for normal robots | 30 | 1 | 600 |
| sm_bwrr_force_giant_delay | Base robot menu usage cooldown for giant robots | 60 | 1 | 600 |
| sm_bwrr_gatebot_chance | Chance to spawn as a gatebot | 25 | 0 | 100 |
| sm_bwrr_giantchance | Chance for the randomly chosen robot be a giant robot | 30 | 0 | 100 |
| sm_bwrr_giantminred | Minimum amount of players in RED team to enable giant robots | 5 | 0 | 8 |
| sm_bwrr_limit_classes | Restrict human BLU players to classes available in the current wave | 1 | 0 | 1 |
| sm_bwrr_maxblu | Maximum amount of human players in BLU team | 4 | 1 | 5 |
| sm_bwrr_minred | Minimum amount of players in RED team to allow joining BLU team | 5 | 0 | 10 |
| sm_bwrr_minred_inprog | Minimum amount of players in RED team to allow joining BLU team while the wave is in progress | 7 | 0 | 10 |
| sm_bwrr_sentry_buster_delay | Delay between human sentry buster spawn | 60 | 30 | 1200 |
| sm_bwrr_sentry_buster_minkills | How many kills a sentry gun must have to spawn a sentry buster | 15 | 5 | 50 |
| sm_bwrr_sentry_buster_profiles | List of comma separated sentry buster profiles to load | valve | N/a | N/a |
| sm_bwrr_spawn_currency | Should human BLU players drop currency when killed | 1 | 0 | 1 |
| sm_bwrr_wave666_fullcrit_chance | Chance for robots spawn with 100% crits on wave 666 | 75 | 0 | 100 |
| sm_bwrr_cosmetics_restriction_mode | Selects the cosmetic items restriction mode. | 0 | 0 | 2 |
| sm_bwrr_spy_teleport_cloak_time | How long should the cloak effect given to spies on teleport last. | 3.0 | 0.0 | 60.0 |
| sm_bwrr_spy_teleport_cloak_cond | Which condition should be aplied to the spy on spawn? 0 = Cloak effect 1 = Halloween Cloak Spell | 1 | 0 | 1 |

# Overrides

| Name | Description | Default Access |
| --- | --- | --- |
| bwrr_boss | Allow spawning as a boss robot | Public |
| bwrr_gatebot | Allow spawning as a gatebot | Public |
| bwrr_joinblue | Allow joining BLU team | Public |
| bwrr_ownloadout | Allow using *own loadout* robots | Public |
| bwrr_sentrybuster | Allow spawning as a sentry buster | Public |