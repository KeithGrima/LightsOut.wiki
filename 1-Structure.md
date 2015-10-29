## Project Structure

The Project has been built using WindowsForms.Buttons where used to simualte tiles. The buttons where inserted in a TableLayoutPanel to represent a grid, this control made it easier to locate child controls since it acts as a table with rows and columns, having controls inserted as cells, this helped when searching for adjacent controls using x and y co-ordinates. 

To simulate a grid, a 2 dimensional array was used to keep track of which nodes are active and their location, the other reason is that its quite fast to iterate through and array and retrieving values through their index. This also gave the project the ability to dynamically re generate a custom board without a fixed number of tiles by supplying a different size in the text fields before re generating the grid.

The Solution is broken down in two parts. 
* LightsOut - WindowsForm Project
* UnitTests - Testing Library with Test Classes & Test Methods

### LightsOut WindowsForms Project

The LightsOut Project was seperated into Controllers and Models. This was mainly done to seperate all the logic acting on the array from the UI class and to also be able to build UnitTests on most of the methods inside the LightMatrixController. 

The only model found in this project is TileButton, this object extends the class Button so as to be able to keep the internal functions of a button while being able to add 2 extra properties. The properties mentioned are "xAxis" and "yAxis" which where used to identify what position the button clicked is at.

### UnitTests Library

The UnitTest Library contains a TestClass with TestMethods, the TestMethods execute most of the functions in LightMatrixController. Each Test performs different checks on each method ensuring that all methods are behaving as expected and returning valid results.