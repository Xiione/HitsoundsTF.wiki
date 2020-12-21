# Commands
`/hitsoundstf`  
**Permission**: n/a  
Display plugin info and version details.
***
`/hitsoundstf help [1-3]`  
**Permission**: n/a  
Display command usage guides.
***
`/hitsoundstf reload`  
**Permission**: hitsoundstf.reload  
Reload the plugin configurations. Note that certain options require a server restart to take effect.
***
`/hitsound`  
**Aliases**: `hs`  
**Permission**: n/a  
Check your current hitsound settings. Displays toggle state, sound effect, volume,  low damage pitch, and high damage pitch.  

`/hitsound toggle [on|off]`  
**Permission**: hitsoundstf.hitsound.toggle  
Toggle your hitsound on or off. If no argument is supplied, it is toggled from its current state.

`/hitsound sound <sound>`  
**Permission**: hitsoundstf.hitsound.sound.\<sound\>  
Change your hitsound effect to the given [Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) value.  
Both the command argument and permission are CASE SENSITIVE. (e.g. `hitsoundstf.hitsound.sound.ENTITY_PLAYER_LEVELUP`)

`/hitsound volume <volume>`  
**Permission**: hitsoundstf.hitsound.volume  
Change your hitsound volume. The provided argument must be a float value between 0.0 and 10.0, inclusive.

`/hitsound lowdmgpitch <pitch>`  
**Permission**: hitsoundstf.hitsound.lowdmgpitch  
Change your hitsound low damage pitch bound. This means that damage dealt at or below the `low-damage` value set in config.yml will play a hitsound at this pitch.  
The provided argument must be a float value between 0.5 and 2.0, inclusive.

`/hitsound highdmgpitch <pitch>`  
**Permission**: hitsoundstf.hitsound.highdmgpitch  
Change your hitsound high damage pitch bound. This means that damage dealt at or above the `high-damage` value set in config.yml will play a hitsound at this pitch.  
The provided argument must be a float value between 0.5 and 2.0, inclusive.
***

