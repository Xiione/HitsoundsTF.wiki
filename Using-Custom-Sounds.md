Using the `hitsound custom` and `killsound custom` commands, players can use custom audio from resource packs as their sounds. 

`/hs custom <sound>`  
**Permission: hitsoundstf.hitsound.custom**  

`/ks custom <sound>`  
**Permission: hitsoundstf.killsound.custom**  

The provided one-word argument must match an internal sound name loaded via resource pack in order to play properly. Otherwise, no sound will be played. Beware, as this means players, given the permission to, can set ANY sound in the game, in the default resource pack or not, as their hitsound or killsound.  
Alternatively, a custom hitsound can be set for a player by the console or an admin using the `hsadmin` command.

The following is an example of how a player could use a custom sound `ding.ogg` as a hitsound, and `dong.ogg` as a killsound.  

### Resource Pack
Inside a resource pack with a valid pack.mcmeta, place `ding.ogg` and `dong.ogg` in `assets\minecraft\sounds`.  
For example, if the name of the resource pack directory is `htfcustomsounds`, the audio files will be located in `htfcustomsounds\assets\minecraft\sounds`.

### sounds.json
In `assets\minecraft`, the files will be registered inside sounds.json, with its internal names set as `mycustomhitsound` and `mycustomkillsound`.
```json
{
  "mycustomhitsound": {
    "sounds": [
      {
        "name": "ding"
      }
    ]
  },
  "mycustomkillsound": {
    "sounds": [
      {
        "name": "dong"
      }
    ]
  }
}
```  

### In-game
Finally, load the resource pack into Minecraft, and once connected to the server with HitsoundsTF installed, set the custom sound as the player's hitsound.  

`/hs custom mycustomhitsound` and `/ks custom mycustomkillsound`  
OR  
`/hsadmin <player> hitsound custom mycustomhitsound` and `/hsadmin <player> killsound custom mycustomkillsound`  


Occasionally, if custom sounds are played too rapidly (e.g., from firing an automatic CrackShot weapon that resets invincibility cooldown), the sounds will briefly stop and start again. In Minecraft's log output, this warning is shown:   

`[Sound engine/WARN]: Maximum sound pool size 8 reached`  

This can be fixed by using a custom sound file with a shorter duration.
If your server is only concerned with vanilla combat, this issue is unlikely to affect normal gameplay.