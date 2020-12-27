# Commands
`/hitsoundstf`  
**Permission: n/a**  
Display plugin info and version details.
***
`/hitsoundstf help [1-3]`  
**Permission: n/a**  
Display command usage guides.
***
`/hitsoundstf reload`  
**Permission: hitsoundstf.reload**  
Reload the plugin configurations. Note that certain options require a server restart to take effect.
***
`/hitsound`  
**Aliases**: `hs`  
**Permission: n/a**  
Check your current hitsound settings. Displays toggle state, sound effect, volume,  low damage pitch, and high damage pitch.  

`/hs toggle [on|off]`  
**Permission: hitsoundstf.hitsound.toggle**  
Toggle your hitsound on or off. If no argument is supplied, it is toggled from its current state.

`/hs sound <sound>`  
**Permission: hitsoundstf.hitsound.sound.\<sound\>**  
Change your hitsound effect to the given [Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) value.  
Both the command argument and permission are CASE-SENSITIVE. (e.g. `hitsoundstf.hitsound.sound.ENTITY_PLAYER_LEVELUP`)

`/hs volume <volume>`  
**Permission: hitsoundstf.hitsound.volume**  
Change your hitsound volume.  
The provided argument must be a float value between 0.0 and 10.0, inclusive.

`/hs lowdmgpitch <pitch>`  
**Permission: hitsoundstf.hitsound.lowdmgpitch**  
Change your hitsound low damage pitch bound. This means that damage dealt at or below the `low-damage` value set in config.yml will play a hitsound at this pitch.  
The provided argument must be a float value between 0.5 and 2.0, inclusive.

`/hs highdmgpitch <pitch>`  
**Permission: hitsoundstf.hitsound.highdmgpitch**  
Change your hitsound high damage pitch bound. This means that damage dealt at or above the `high-damage` value set in config.yml will play a hitsound at this pitch.  
The provided argument must be a float value between 0.5 and 2.0, inclusive.  

For damage dealt between low-damage and high-damage, the pitch is scaled between the lowdmgpitch and highdmgpitch values, depending on which of the two is greater. If your lowdmgpitch and highdmgpitch values are equal, the SAME pitch will be played for all damage dealt.

`/hs custom <sound>`  
**Permission: hitsoundstf.hitsound.custom**  
Change your hitsound to a custom sound of the given internal name. The sound name is CASE-SENSITIVE. See [Using Custom Sounds](https://github.com/Xiione/HitsoundsTF/wiki/Using-Custom-Sounds).
***
`/killsound`  
**Aliases**: `ks`  
**Permission: n/a**  
Check your current killsound settings. **This command uses the same subcommands and syntax as the** `hitsound` **command.**

`/ks toggle [on|off]`  
**Permission: hitsoundstf.killsound.toggle**  
Toggle your killsound on or off. If no argument is supplied, it is toggled from its current state.

`/ks sound <sound>`  
**Permission: hitsoundstf.killsound.sound.\<sound\>**  
Change your killsound effect to the given [Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) value.  

`/ks volume <volume>`  
**Permission: killsoundstf.hitsound.volume**  
Change your killsound volume.  
The provided argument must be a float value between 0.0 and 10.0, inclusive.

`/ks lowdmgpitch <pitch>`  
**Permission: hitsoundstf.killsound.lowdmgpitch**  
Change your killsound low damage pitch bound.  
The provided argument must be a float value between 0.5 and 2.0, inclusive.

`/ks highdmgpitch <pitch>`  
**Permission: hitsoundstf.killsound.highdmgpitch**  
Change your killsound high damage pitch bound.  
The provided argument must be a float value between 0.5 and 2.0, inclusive.  

`/ks custom <sound>`  
**Permission: hitsoundstf.killsound.custom**  
Change your killsound to a custom sound of the given internal name. See [Using Custom Sounds](https://github.com/Xiione/HitsoundsTF/wiki/Using-Custom-Sounds).
***
`/hsadmin <player> <hitsound|killsound> [<setting> <value>]`  
**Permission: hitsoundstf.set.admin**  
Check or change the hitsound or killsound settings of an online player. This command can also be used by the console.
The final two arguments use the same structure and syntax as the `hitsound` and `killsound` commands.  


#  Additional Permissions
**hitsoundstf.\***: Allows full plugin administrator access (Default: OP)  
Children:  
* hitsoundstf.reload
* hitsoundstf.set.admin
* hitsoundstf.set.all
***
**hitsoundstf.notifyupdate**: Permission to receive notification when plugin is outdated (Default: false)
***
**hitsoundstf.hitsound.sound.all**: Permission to change hitsound to ANY sound effect  
**hitsoundstf.killsound.sound.all**: Permission to change killsound to ANY sound effect  
***
**hitsoundstf.set.all**: Permission to freely modify all personal hitsound and killsound settings  
Children:
* hitsoundstf.hitsound.toggle
* hitsoundstf.killsound.toggle
* hitsoundstf.hitsound.sound.all
* hitsoundstf.killsound.sound.all
* hitsoundstf.hitsound.volume
* hitsoundstf.hitsound.lowdmgpitch
* hitsoundstf.hitsound.highdmgpitch
* hitsoundstf.killsound.volume
* hitsoundstf.killsound.lowdmgpitch
* hitsoundstf.killsound.highdmgpitch
* hitsoundstf.hitsound.custom
* hitsoundstf.killsound.custom
***
**hitsoundstf.set.limited**: Permission to modify all personal hitsound and killsound settings except sound effect  
Children: Same as **hitsoundstf.set.all**, EXCLUDING:  
* hitsoundstf.hitsound.sound.all
* hitsoundstf.killsound.sound.all
* hitsoundstf.hitsound.custom
* hitsoundstf.killsound.custom