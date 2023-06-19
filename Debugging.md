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
3. Save and Delete SANDBOX_0_0_0_.sbsB5 (otherwise our changes will not be updated)