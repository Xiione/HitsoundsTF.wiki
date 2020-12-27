Using the `hitsound custom` and `killsound custom` commands, players can use custom audio from resource packs as their sounds. 

`/hs custom <sound>`  
**Permission: hitsoundstf.hitsound.custom**  
`/ks custom <sound>`  
**Permission: hitsoundstf.killsound.custom**  

The provided one-word argument must match an internal sound name loaded via resource pack in order to play properly. Otherwise, no sound will be played. Beware, as this means players, given the permission to, can set ANY sound in the game, in the default resource pack or not, as their hitsound or killsound.  

The following is an example of how one could use a custom sound `ding.ogg` as their HitsoundsTF hitsound.

## sounds.json
```json
{
  "htf.ding": {
    "sounds": [
      {
        "name": "ding"
      }
    ]
  }
}
```  


