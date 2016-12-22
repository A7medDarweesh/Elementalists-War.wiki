Battle, pre-battle and post battle flows goes here.   
# pre-battle init   
## loading enemy warriors  
1. get the enemy list from the level row   
2. for each one find the row from the warriors data table.   
3. initialize warrior status struct from this row.   
4. if scale with player level is true, get the class struct from the classes data table using the class key in the warrior status struct and scale the warrior status.   
5. if not-unique, get the mesh from the meshes datatable using the key in the class struct. Otherwise use the key from the warrior status struct.   
6. spawn a warrior using the status struct and the mesh from the last step.   

## Loading player warriors   
1. get the player warriors selected from the warrior selection screen.   
2. repeat the steps from loading enemy warriors.   

# Battle flow   
