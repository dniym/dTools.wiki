`# dNiym's Toolkit`
`#General:  #General config options`

`General:`
  `SpawnWorldName: spawn          #REQUIRED SETTING - should be whatever world you wish to use as a spawn world for the players`
  `NetherWorld: Main2019_nether   #REQUIRED SETTING - should be the nether world `
  `MaxLegalY: 127                 #REQUIRED SETTING - Maximum Y height allowed for building (will need to change in 1.19)`
  `MainWorldName: main2019        #REQUIRED SETTING - should be the main play world for the players.`

  `EnableRandomSpawn: true        #OPTIONAL SETTING - Turns on the random teleport portal uses the values below to generate locations.`
  `MinX: -19998                   #                 - The minimum X from the world origin 0,0,0 the portal will use.`
  `MinZ: -19998                   #                 - The minimum Z from the world origin 0,0,0 the portal will use.`
  `MaxX: 19998                    #                 - The maximum X from the world origin 0,0,0 the portal will use.`
  `MaxZ: 19998                    #                 - The maximum Z from the world origin 0,0,0 the portal will use.`
  `PortalRegion: randportal       #                 - the name of the region used for the portal, any player that enters this region`
                                 `#                 - will be teleported to a random location in <MainWorldName>`
  `EnableEndPit: true             #OPTIONAL SETTING - Turns on the random teleport portal for the <MainWorldName>+The_End`
  `EndGateOffset: 0,69,0          #                 - Most end gates spawn at Y level 69 usually 0,69,0 is fine for this setting`
  `EndPitPortalRegion: end_pit    #                 - The name of the region players walk into to trigger the pit.`
  `EndPitCenter: 23,64,14         #                 - center point of where the particle effects for the pit will happen.`
  `EndPitItem: ENDER_EYE          #                 - Item players must have in their inventory to use the end pit.`
  `EndPitPrice: 3                 #                 - quantity of <EndPitItem> a player must have to activate the pit.`
  `EndMaxX: 50                    #                 - maximum distance on the X axis to look for valid spawn points.`
  `EndMaxZ: 50                    #                 - maximum distance on the Z axis to look for valid spawn points.`
                                 `#                 - try to avoid making the EndMaxX / EndMaxZ any larger than needed.`

  `PVPToggle: true                #OPTIONAL SETTING - if true players are allowed to toggle pvp on/off with the /pvp command.`
  `ClosedWorld: normworld         #OPTIONAL SETTING - Any non-op player will be kicked out of this world and sent to spawn if they enter/login/tp to it.`

  `BlockHomeBackToSpawn: false    #OPTIONAL SETTING - prevents players from being able to use /back or /home to a position in the spawn world.`
                                 `#                   shouldn't really be needed if you use SPAWN_ regions properly.`

  `CombatLogEnable: true          #OPTIONAL SETTING - should dTools handle combat logging or not`
  `CombatLogTimeSeconds: 15       #                 - how long a player must go without taking/giving damage before combat log expires`
  `CombatLogBlockCmds: home,back,tp,tpaccept,tpa,tpahere,disguise,blockdisguise,pet,god,gamemode,vanish,heal,repair,enchant,kill,kick,ban,mute`
                                 `#specific commands to block while a player is combat logged (auto searches for command aliases)`

  `#Days To Map Reset   (please don't mess with these unless you're dNiym they will clear all players homes/back/faction once the date expires)`
  `ResetDateMS: 1470024000000   `

  `BendingArena: true             #Should dTools manage auto-resetting arenas?`
`Arenas:`
  `arena,5:                       #Arena id number`
    `Schematic: Arena1            #worldedit schematic to paste when the arena is reset.`
    `Active: Arena_1_Area         #the active area of the arena (detects when players are inside)`
    `Yoffset: 0                   #how much to offset the schematic up or down`
    `Version: 3                   #current version of the arena reset code, do not change.`
    `AllowItems: true             #OPTIONAL - specify if items are allowed in the arenas (defaults to false)`
    `Tutorial: true               #OPTIONAL - for tutorial arenas, disables random spawns into the arena (default to false)`
    `MobCap: 10                   #OPTIONAL - limits the number of mob spawns inside an arena to the specified number.`
    
 
