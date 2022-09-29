We have a few special names for worldguard regions.   When these are used they have various effects on regular players.
To use one of these special regions you MUST prefix the region name with one of the following types.  For example, to prevent players from using bending abilities on the avatar server in the region named spawn.   you would create a region surrounding the area and name it NOBENDING_spawn.

NOTE: All opped players bypass these flags, except for NOBENDING_ that should still block everyone.

1)  NOBENDING_ regions  - Prevents players from using bending abilities (only servers where bending is allowed obviously).

2)  SPAWN_     regions  - These regions only work in the spawn world on the server.   The spawn MUST be encompassed by a SPAWN_ region, otherwise if players walk out or teleport out of this area and are not in a SPAWN_ region they will be sent back to the spawn world spawn point... NOTE: if the spawn point is not inside a SPAWN_ region the player will be looped in a "sending you back to spawn" loop so be sure this is properly set up before players join.

3)  NOPLAYERS_  - This is the opposite of a SPAWN_ region, if a player walks into this region (in any world) they will be sent back to spawn.  This is useful if you wish to prevent players from entering an area while a staff investigation is going on, or for mini games that do not exist in the spawn world.   You may also use an ALLOWPLAYERS_ region inside a NOPLAYERS_ region and players will be able to enter the second region inside the first and not get teleported out.

4)  ALLOWPLAYERS_   - This region only functions if it is inside a NOPLAYERS_ region.   For example if you have a minigame with smallish areas where players should be allowed, but want to prevent them from escaping and exploring the area around the play area.   You would set up a NOPLAYERS_ region around the entire area, then go into each of the areas that players should be allowed and create ALLOWPLAYERS_ regions inside it.    

