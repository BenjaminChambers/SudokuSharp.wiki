
# SudokuSharp


## Board

The basic Sudoku class. It contains a grid of cells with values of 0-9; 0 corresponds to an empty cell, and the other digits the possible values.


### Constructor

Initializes a new instance of the class, completely blank (ie every cell is empty).


### Constructor(src)

Copies an instance of the class.

| Name | Description |
| ---- | ----------- |
| src | *SudokuSharp.Board*<br>The source. |

### CreatePuzzle(Solution, Seed)

Creates a puzzle with guaranteed to have your provided solution as the unique solution available.

| Name | Description |
| ---- | ----------- |
| Solution | *SudokuSharp.Board*<br>Your provided solution. |
| Seed | *System.Int32*<br>The seed for the random generator. |


#### Returns

A with many cells blanked out. It is not guaranteed to have the minimum number of clues (clue removal order could affect this), nor is it guaranteed to be any particular level of difficulty.


### CreatePuzzleAsync(Solution, Seed)

Creates a puzzle with guaranteed to have your provided solution as the unique solution available.

| Name | Description |
| ---- | ----------- |
| Solution | *SudokuSharp.Board*<br>Your provided solution. |
| Seed | *System.Int32*<br>The seed for the random generator. |


#### Returns

A with many cells blanked out. It is not guaranteed to have the minimum number of clues (clue removal order could affect this), nor is it guaranteed to be any particular level of difficulty.


### CreateSolution(Seed)

Creates a random Sudoku board, using the provided Seed for the randomizer. If a board could not be created, it will return a Null value.

| Name | Description |
| ---- | ----------- |
| Seed | *System.Int32*<br>The seed to use for the random number generator. |


#### Returns

A with all cells filled in.


### CreateSolutionAsync(Seed)

Creates a random Sudoku board, using the provided Seed for the randomizer. If a board could not be created, it will return a Null value.

| Name | Description |
| ---- | ----------- |
| Seed | *System.Int32*<br>The seed to use for the random number generator. |


#### Returns

A with all cells filled in.


### ExistsUniqueSolution

Verifies the existance of a unique solution


### GetCandidates(Where)

Gets a list of the values which may go here.

| Name | Description |
| ---- | ----------- |
| Where | *SudokuSharp.Location*<br>The of the cell to check. |


#### Returns

A of possible values. We start with a list of digits 1-9, and remove any which are found in the same row, column, or zone.


### GetCell(Where)

Gets the value of a given cell.

| Name | Description |
| ---- | ----------- |
| Where | *SudokuSharp.Location*<br>The cell to check; may be provided as either an instance of or the integer index of the cell. |


#### Returns




### IsSolved

Returns whether or not the particular puzzle is solved.


### IsValid

Returns whether this particular puzzle MAY be solved. Certain conditions are known to invalidate a puzzle, preventing the existence of a unique solution. This checks for those conditions.


### Item(SudokuSharp.Location)

Overrides array indexing (suare brackets []) for accessing locations in the Grid. Essentially, it's another way to access GetCell and PutCell. You may use where = new (x,y); result = myGrid[where]; myGrid[where] = result;

| Name | Description |
| ---- | ----------- |
| where | *Unknown type*<br>The to access. |


#### Returns




### PutCell(Where, value)

Fills a cell in.

| Name | Description |
| ---- | ----------- |
| Where | *SudokuSharp.Location*<br>The of the cell to fill. |
| value | *System.Int32*<br>The value to place; 0 for clear, or 1-9. |

### Solve

Attempts to fill in all cells in a puzzle using brute force. The original puzzle remains unchanged.


#### Returns

 If successful, a new instance of will be returned with all cells filled in. If unsuccesful, a value of null will be returned. 


## Cell

The is returned by the Puzzle class. It contains useful information about every location in a Sudoku game, including:


### Constructor(Where, Type, Value, Pencils)

Initializes a new instance of the class.

| Name | Description |
| ---- | ----------- |
| Where | *SudokuSharp.Location*<br>The . |
| Type | *SudokuSharp.CellType*<br>The . |
| Value | *System.Int32*<br>The number that is there. |
| Pencils | *System.Boolean[]*<br>A array of values representing the pencil marks; true for present, false for clear. Note that the array contains values for 0-9 even though a pencil mark for 0 (clear) doesn't make sense. This just makes the handling easier. |

### PencilMarks

Gets a array of the pencil marks.


### Type

The of the cell.


### Value

The number placed in the .


### Where

The of the .


## CellType

s are used to define how a cell on a Sudoku board was filled in. Possible values are Empty, Solution, or Guess.


### Empty

The Empty value represents a cell which is blank.


### Given

The Given value represents a cell which is filled in at the start of the puzzle. In some terminologies this is called a Hint.


### Guess

The Guess value represents a cell which was filled in by the user. This may or may not be the correct value for the cell.


## History.Guess

A is a number placed on the board by the user. It may or may not be correct. This class implements for use in undo/redo lists.


### Constructor(Target, Where, Value)

Initializes a new instance of the class.

| Name | Description |
| ---- | ----------- |
| Target | *SudokuSharp.Board*<br>The board being played. |
| Where | *SudokuSharp.Location*<br>The of the guess. |
| Value | *System.Int32*<br>The number to place. |

### Apply

Performs this action. Inherited from .


### Undo

Undoes this instance, returning the target to its prior state. Inherited from


## History.IHistoryAction

This interface is used in the Undo / Redo lists of the Puzzle class.


### Apply

Applies this instance.


### Undo

Undoes this instance.


## Location

The Location class is a reference to a specific cell on a Sudoku board. It is internally represented as an integer for performance, but contains many useful methods


### Constructor(idx)

Initializes a new instance of the class.

| Name | Description |
| ---- | ----------- |
| idx | *System.Int32*<br>The cell . |

### Constructor(Column, Row)

Initializes a new instance of the class. Instead of specifying the index of the cell, you may specify the row and column to use. The parameters are specified in Column, Row order to match the X,Y convention.

| Name | Description |
| ---- | ----------- |
| Column | *System.Int32*<br>The column. |
| Row | *System.Int32*<br>The row. |

### All

Gets a collection of all indices, which may be iterated via foreach


### Column

Gets the column of the specified .


### GetConflictingIndices

Gets the cells which may cause conflicts with this one.


#### Returns

An [] array of all the indices in the current row, column, or zone. These are the only cells which may conflict with this cell.


### GetConflictingIndices(Index)

Returns a list of of every Index which is either in the same row, column or zone as the selected .

| Name | Description |
| ---- | ----------- |
| Index | *System.Int32*<br>The index. |


#### Returns




### Index

Gets the index.


### IsBlockedBy(CompareTo)

Determines whether [the specified CompareTo] is either of the same row, column or zone as the calling instance.

| Name | Description |
| ---- | ----------- |
| CompareTo | *SudokuSharp.Location*<br>The to be compared. |


#### Returns

True or False


### IsSameColumn(CompareTo)

Determines whether [is same Column] [the specified CompareTo].

| Name | Description |
| ---- | ----------- |
| CompareTo | *SudokuSharp.Location*<br>The to be compared. |


#### Returns

True or False


### IsSameRow(CompareTo)

Determines whether [is same row] [the specified CompareTo].

| Name | Description |
| ---- | ----------- |
| CompareTo | *SudokuSharp.Location*<br>The to be compared. |


#### Returns

True or False


### IsSameZone(CompareTo)

Determines whether [is same Zone] [the specified CompareTo].

| Name | Description |
| ---- | ----------- |
| CompareTo | *SudokuSharp.Location*<br>The to be compared. |


#### Returns

True or False


### op_Implicit(Where)~System.Int32

Performs an implicit conversion from to .

| Name | Description |
| ---- | ----------- |
| Where | *SudokuSharp.Location*<br>The to be cast. |


#### Returns

 The location Index, as an integer 


### op_Implicit(index)~SudokuSharp.Location

Performs an implicit conversion from to .

| Name | Description |
| ---- | ----------- |
| index | *System.Int32*<br>The cell . |


#### Returns

 A new . 


### Row

Returns the Row of the specified .


### Zone

Gets the zone of the specified .


## PencilGrid

A grid for keeping track of all the pencil marks. Many players will mark in a cell the values that may be placed there; this is represented by an array of values for every on the board.


### Constructor

Initializes a new instance of the class with all fields blank.


### Constructor(src)

Initializes a new instance of the class, with pencil marks for everywhere a number is a candidate.

| Name | Description |
| ---- | ----------- |
| src | *SudokuSharp.Board*<br>The to work off of. |

### Clear(where, value)

Clears the specified pencil mark.

| Name | Description |
| ---- | ----------- |
| where | *SudokuSharp.Location*<br>The to clear. |
| value | *System.Int32*<br>The number to clear. |


#### Returns




### Get(where, value)

Returns whether a pencil mark is present.

| Name | Description |
| ---- | ----------- |
| where | *SudokuSharp.Location*<br>The to check. |
| value | *System.Int32*<br>The number to check. |


#### Returns




### GetMarks(where)

Returns an array of all the pencil marks at a given . It is an array of 10 booleans, so you may access it using 1-9 for the given cell values. (I know, it doesn't make sense to have a pencil mark for 0, just ignore that index)

| Name | Description |
| ---- | ----------- |
| where | *SudokuSharp.Location*<br>The . |


#### Returns




### Set(where, value)

Sets a pencil mark.

| Name | Description |
| ---- | ----------- |
| where | *SudokuSharp.Location*<br>The to set. |
| value | *System.Int32*<br>The number to set. |


#### Returns




### Toggle(where, value)

Toggles the specified pencil mark.

| Name | Description |
| ---- | ----------- |
| where | *SudokuSharp.Location*<br>The to toggle. |
| value | *System.Int32*<br>The number to toggle. |


#### Returns




## Puzzle

The composite class is an example of a higher-level Sudoku board. If you are building a Sudoku application and wish to have as much functionality as possible provided, use this class.


### Constructor

Default constructor.


### Constructor(Solution, Givens)

Initializes a new instance of the class, using the supplied solution and givens.

| Name | Description |
| ---- | ----------- |
| Solution | *SudokuSharp.Board*<br>A representing the solved puzzle. |
| Givens | *SudokuSharp.Board*<br>A representing the initial state of the puzzle. |

### Constructor(Seed)

Initializes a new instance of the class. The solution and givens are both generated using the same random seed.

| Name | Description |
| ---- | ----------- |
| Seed | *System.Int32*<br>The random seed to use. |

### AutoPencilMarkClearing

Indicates whether conflicting pencil marks should be automatically cleared when placing values in cells.


### GetCell(Where)

Returns a with relevant information about that on the board.

| Name | Description |
| ---- | ----------- |
| Where | *SudokuSharp.Location*<br>The . |


#### Returns




### IsCorrect(Where)

Determines whether the specified cell matches the solution.

| Name | Description |
| ---- | ----------- |
| Where | *SudokuSharp.Location*<br>The to check. |


#### Returns




### PutCell(Where, Value)

Fills a cell in. It also creates a step in the Undo list. If the property is true, then the corresponding Pencil Marks are also cleared (and the step in the Undo list will contain the necessary information to restore them if necessary).

| Name | Description |
| ---- | ----------- |
| Where | *SudokuSharp.Location*<br>The where. |
| Value | *System.Int32*<br>The value. |

### Redo

Redoes one step of actions, and moves that step back to the Undo stack.


### Undo

Undoes one step of actions, and moves that step to the Redo stack.


