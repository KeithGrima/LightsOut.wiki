## UnitTests

All the tests can be found in the LightsOutTest Class within the UnitTest Library. The tests can be executed within the Visual Studio(2015) from the Text Explorer window either as a group or individually. Current tests have been built to simulate and manipulate a 5x5 matrix. As a whole the current tests execute most of the functions found in the LightMatrixController class, which is the same class used by the UI. Since the array is encapsulated within the class all logic which is acting on this array is also located here, thus the LightBoard.cs(UI Class) has only logic related to the UI and is in no way manipulating the array. 

## Test Classes
* LightsOutTest (Tests for LightsOut Project)

### Tests Methods
* LightsOutTest.TestCheckMatrixLength
* LightsOutTest.TestMatrixForLitTiles
* LightsOutTest.TestSetAllTrue
* LightsOutTest.TestAddjacentTiles
* LightsOutTest.TestValidateNonCompleteBoard
* LightsOutTest.TestValidateCompleteBoard
* LightsOutTest.TestGetCellValue
* LightsOutTest.TestToggleCell
* LightsOutTest.TestOutOfRangeToggle
* LightsOutTest.TestAddjacentTileLimitOutOfRange
* LightsOutTest.TestFinalClickUpperLeft
* LightsOutTest.TestFinalClickLowerLeft
* LightsOutTest.TestFinalClickLowerRight
* LightsOutTest.TestFinalClickUpperRight
* LightsOutTest.TestFinalClickCenter