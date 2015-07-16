A value of type Cell is returned by the GetCell method on the composite Puzzle class. It is, itself, a composite of the following member fields:

Location Where
int Value
CellType Type
ReadOnlyCollection<bool> PencilMarks

The Location represents where on the board the cell is located.
The Value is the number in that space
The Type represents how that value was filled, and may have one of three values:
CellType.Empty: An empty cell
CellType.Given: The number was pre-filled as part of the initial puzzle. In some Sudoku terminologies, these are referred to as Hints.
CellType.Guess: The number was filled by the user, and may or may not be correct.

The PencilMarks collection is guaranteed to be an array of 10 Boolean values that indicate whether or not the user has marked that number as possible in that space.
