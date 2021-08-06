**Question**: How do I disable class restrictions so all classes can be used?

**Answer**: Set the convar *sm_bwrr_limit_classes* to 0.

---

**Question**: Can I play as a tank?

**Answer**: No.

---

**Question**: After the robots win I instantly get set back to red and trying to rejoin blue does not work. Why?

**Answer**: This is the *Cooldown* feature. To disable it, set the convar *sm_bwrr_antispam* to 0.

---

**Question**: Giants are not available, why?

**Answer**: Giants availability is based on the number of RED players. This is controlled by the convar *sm_bwrr_giantminred*.

---

**Question**: Players in RED team can't read the chat messages from BLU team, how can I fix this?

**Answer**: TF2 seems to block chat messages from BLU team on MvM. This can be solved by installing the *[AllChat](https://forums.alliedmods.net/showthread.php?p=1593727)* or *[Chat Processor](https://forums.alliedmods.net/showthread.php?t=286913)* plugin.
Chat Processor is recommended over AllChat.

---

**Question**: Robots don't have cosmetics items and demoman's shields (also snipers don't have the razorback).

**Answer**: Your TF2Wearables API gamedata is outdated.

---

**Question**: I'm getting this error: `tf_bwr_redux.smx ([TF2] Be With Robots Redux): Native "TF2Attrib_SetFromStringValue" was not found`

**Answer**: Your TF2Attributes plugin is outdated. You need the version 1.7.0 or better.