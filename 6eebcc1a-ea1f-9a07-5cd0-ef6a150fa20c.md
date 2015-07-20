# SudokuSharp Namespace
 

\[Missing <summary> documentation for "N:SudokuSharp"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="c55d5c8a-0a52-c68c-0579-94b7d492f477">Board</a></td><td>
The basic Sudoku class. It contains a grid of cells with values of 0-9; 0 corresponds to an empty cell, and the other digits the possible values.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="a0b8e545-6fc8-5f55-4e11-5644ba29376c">Cell</a></td><td>
The <a href="a0b8e545-6fc8-5f55-4e11-5644ba29376c">Cell</a> is returned by the Puzzle class. It contains useful information about every location in a Sudoku game, including:</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="72d0797c-d217-fa55-423f-64de560b8ff6">Location</a></td><td>
The Location class is a reference to a specific cell on a Sudoku board. It is internally represented as an integer for performance, but contains many useful methods</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="253923be-0d0b-aa10-ed9a-c1ab9d5544c9">PencilGrid</a></td><td>
A grid for keeping track of all the pencil marks. Many players will mark in a cell the values that may be placed there; this is represented by an array of <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> values for every <a href="72d0797c-d217-fa55-423f-64de560b8ff6">Location</a> on the board.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="6d06ff94-7b3d-6f83-ebf5-41184b6dcd02">Puzzle</a></td><td>
The composite <a href="6d06ff94-7b3d-6f83-ebf5-41184b6dcd02">Puzzle</a> class is an example of a higher-level Sudoku board. If you are building a Sudoku application and wish to have as much functionality as possible provided, use this class.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="7d37d1c8-ff77-06d5-12c5-af2e92f932ac">CellType</a></td><td><a href="7d37d1c8-ff77-06d5-12c5-af2e92f932ac">CellType</a>s are used to define how a cell on a Sudoku board was filled in. Possible values are Empty, Solution, or Guess.</td></tr></table>&nbsp;
