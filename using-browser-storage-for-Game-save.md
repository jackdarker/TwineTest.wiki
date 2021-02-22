Snowman does not come with an fully fledged solution to sore/restore a save-game.  
It has some functions to extract the game-data as compressed json and restore this game-data from it.  
But we have to take care:
* to provide a GUI for the user
* write the json to a file or another storage location
* read the json from a storage 
* maybe run some additional logic, f.e. to fix a save-game created in a previous version

I now want to show what I did (Part1): 

