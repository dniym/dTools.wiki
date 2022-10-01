
# dNiym's Toolkit <BR>
<PRE>
<BR>
<H3>THE FOLLOWING ITEMS ARE REQUIRED FOR dTools TO LOAD!</H3>
General:<BR>  
  SpawnWorldName: spawn          # -should be whatever world you wish to use as a spawn world for the players<BR>
  NetherWorld: Main2019_nether   # -should be the nether world <BR>
  MaxLegalY: 127                 #  Maximum Y height allowed for building (will need to change in 1.19)<BR>
  MainWorldName: main2019        # should be the main play world for the players.<BR>
<BR>
<h3>THE FOLLOWING SETTINGS ARE OPTIONAL AND DO NOT NEED TO BE SET</h3>
<BR>
  EnableRandomSpawn: true        #  Turns on the random teleport portal uses the values below to generate locations.<BR>
  MinX: -19998                   #                 - The minimum X from the world origin 0,0,0 the portal will use.<BR>
  MinZ: -19998                   #                 - The minimum Z from the world origin 0,0,0 the portal will use.<BR>
  MaxX: 19998                    #                 - The maximum X from the world origin 0,0,0 the portal will use.<BR>
  MaxZ: 19998                    #                 - The maximum Z from the world origin 0,0,0 the portal will use.<BR>
  PortalRegion: randportal       #                 - the name of the region used for the portal, any player that enters this region<BR>
                                 #                 - will be teleported to a random location in {MainWorldName}<BR>
<BR>
  EnableEndPit: true             #  Turns on the random teleport portal for the {MainWorldName}_The_End<BR>
  EndGateOffset: 0,69,0          #                 - Most end gates spawn at Y level 69 usually 0,69,0 is fine for this setting<BR>
  EndPitPortalRegion: end_pit    #                 - The name of the region players walk into to trigger the pit.<BR>
  EndPitCenter: 23,64,14         #                 - center point of where the particle effects for the pit will happen.<BR>
  EndPitItem: ENDER_EYE          #                 - Item players must have in their inventory to use the end pit.<BR>
  EndPitPrice: 3                 #                 - quantity of {EndPitItem} a player must have to activate the pit.<BR>
  EndMaxX: 50                    #                 - maximum distance on the X axis to look for valid spawn points.<BR>
  EndMaxZ: 50                    #                 - maximum distance on the Z axis to look for valid spawn points.<BR>
                                 #                 - try to avoid making the EndMaxX / EndMaxZ any larger than needed.<BR>
<BR>
  PVPToggle: true                #  if true players are allowed to toggle pvp on/off with the /pvp command.<BR>
  ClosedWorld: normworld         #  Any non-op player will be kicked out of this world and sent to spawn if they enter/login/tp to it.<BR>
<BR>
  BlockHomeBackToSpawn: false    #  prevents players from being able to use /back or /home to a position in the spawn world.<BR>
                                 #                   shouldn't really be needed if you use SPAWN_ regions properly.<BR>
<BR>
  CombatLogEnable: true          #  should dTools handle combat logging or not<BR>
  CombatLogTimeSeconds: 15       #                 - how long a player must go without taking/giving damage before combat log expires<BR>
  CombatLogBlockCmds: home,back,tp,tpaccept,tpa,tpahere,disguise,blockdisguise,pet,god,gamemode,vanish,heal,repair,enchant,kill,kick,ban,mute<BR>
                                 #specific commands to block while a player is combat logged (auto searches for command aliases)<BR>
  DisableRegenNerf: true         #disables the regen nerf that occurs when players are combat tagged
<BR>
  #Days To Map Reset   (please don't mess with these unless you're dNiym they will clear all players homes/back/faction once the date expires)<BR>
  ResetDateMS: 1470024000000   <BR>
<BR>
  BendingArena: true             #Should dTools manage auto-resetting arenas?<BR>
Arenas:<BR>
  arena,5:                       #Arena id number<BR>
    Schematic: Arena1            #worldedit schematic to paste when the arena is reset.<BR>
    Active: Arena_1_Area         #the active area of the arena (detects when players are inside)<BR>
    Yoffset: 0                   #how much to offset the schematic up or down<BR>
    Version: 3                   #current version of the arena reset code, do not change.<BR>
    AllowItems: true             #OPTIONAL - specify if items are allowed in the arenas (defaults to false)<BR>
    Tutorial: true               #OPTIONAL - for tutorial arenas, disables random spawns into the arena (default to false)<BR>
    MobCap: 10                   #OPTIONAL - limits the number of mob spawns inside an arena to the specified number.<BR>
   </PRE> 
 