## LightMatrixController

This class is used to generate and manipulate the array/matrix that is used to play the game and setup the UI. Mostly all the functions in this class act on the array generated and in no way should the array be manipulated externally. 

Functions 
* GenerateMatrix
* ValidateBoard
* GetAddjacentCells
* GetCellValue
* LightAll
* ToggleCell
* RandomBool

### GenerateMatrix

Creates a 2 dimensional array using the dimensions supplied. This method returns the array with the state of all tiles. This array will used to generate the UI.

### ValidateBoard

Loops the array to check if all values are true. This method determines if the game is won or not.

### GetAddjacentCells

This method gets all adjacent tiles of the button clicked and updates the state of all tiles. It returns a List of which buttons need to have their state(color) updated while also filtering out any tiles that are not within the range of the board.

Cells Targeted by this call: Clicked Tile, One Up of Clicked Tile, One Down of clicked Tile, One to the Left of clicked Tile and One to the right of clicked Tile. (Plus Symbol)

### GetCellValue

Searches array using index and returns the value of that position.

### LightAll

Sets all values in array to true. 

### ToggleCell

Switches the value of the cell of the position supplied.

### RandomBool

Generates a Random Boolean with a 10% chance of getting "true" as a result. This method is used to determine if a tile should be lit(true).