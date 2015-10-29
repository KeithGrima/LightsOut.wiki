## Project Structure

The Project has been built using WindowsForms using Buttons to simualte tiles. The buttons where inserted in a TableLayoutPanel to represent a grid, this control made it easier locating child controls since it acts as a table with rows and columns, having controls inserted as cells, thus was able to search for adjacent controls using x and y co-ordinates. 

To manage the matrix the project was built using a 2 dimensional to keep track of which nodes are active, the other reason is that its quite fast to iterate through and array. This also gave the project the ability to dynamically re generate a custom board without a fixed number of tiles.

The Solution is broken down in two parts. 
* LightsOut - WindowsForm Project
* UnitTests - Testing Library with Test Classes & Test Methods

### LightsOut WindowsForms Project

The LightsOut Project was seperated into controllers and models. This was done mainly to be able to build UnitTests on the methods used by the UI. In the controllers you will find all the methods used by the UI to manipulate the matrix. The only model in this project is TileButton, this object extends the Button Control so as to be able to keep the functions of a button and also be able to add 2 extra properties.

### UnitTests Library
