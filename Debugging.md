### Help my static encounters seem broken
1. Remove all NPC grids
2.  /MES.Debug.ClearStaticEncounters  and /MES.Debug.ClearUniqueEncounters
3. save and reload the game


### Help my station 27 asteroid is missing or not in the right place
1. Goto the right save file.
* SE stores the save files in a profile folder within AppData: Open the Run dialog (Windows key + R) 
* copy/paste the following in the run dialog: `%AppData%\SpaceEngineers\Saves\` and press OK to open File Explorer
* You should see 2 folders, 1234567891011 is the offline profile, so open the other one and you will find your individual world save folders.`

2.  Open SANDBOX_0_0_0_.sbs, and find Station27-Asteroid MyObjectBuilder_EntityBase. Update the postion to this `<Position x="1073109.06" y="-34.97" z="-11476.01" />`
```xml
    <MyObjectBuilder_EntityBase xsi:type="MyObjectBuilder_VoxelMap">
      <SubtypeName />
      <EntityId>127282486861692308</EntityId>
      <PersistentFlags>CastShadows InScene</PersistentFlags>
      <Name>Station27-Asteroid</Name>
      <PositionAndOrientation>
        <Position x="1073109.06" y="-34.97" z="-11476.01" />
        <Forward x="0.930415332" y="-0.0194084458" z="0.3659926" />
        <Up x="0.0642227" y="0.991779864" z="-0.1106713" />
        <Orientation>
          <X>-0.05782862</X>
          <Y>-0.8244102</Y>
          <Z>0.0276751965</Z>
          <W>0.5623502</W>
        </Orientation>
      </PositionAndOrientation>
      <LocalPositionAndOrientation xsi:nil="true" />
      <ContentChanged>false</ContentChanged>
      <BoulderPlanetId xsi:nil="true" />
      <BoulderSectorId xsi:nil="true" />
      <BoulderItemId xsi:nil="true" />
      <CreatedByUser>true</CreatedByUser>
      <StorageName>Station27-Asteroid</StorageName>
    </MyObjectBuilder_EntityBase>
```

2a. Make sure you have this file.

![image](https://github.com/CptArthur/Ares-at-War-part-1/assets/59366211/0316d263-e459-4be2-8a7c-0c5773da3e52)

If not download it here 
https://cdn.discordapp.com/attachments/1099094861988233278/1120355186850943056\Station27-Asteroid.vx2

3. Save and Delete SANDBOX_0_0_0_.sbsB5 (otherwise our changes will not be updated)

