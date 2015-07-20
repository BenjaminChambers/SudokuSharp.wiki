# Puzzle Constructor (Board, Board)
 

Initializes a new instance of the <a href="6d06ff94-7b3d-6f83-ebf5-41184b6dcd02">Puzzle</a> class, using the supplied solution and givens.

**Namespace:**&nbsp;<a href="6eebcc1a-ea1f-9a07-5cd0-ef6a150fa20c">SudokuSharp</a><br />**Assembly:**&nbsp;SudokuSharp (in SudokuSharp.dll) Version: 1.6.5678.37352

## Syntax

**C#**<br />
``` C#
public Puzzle(
	Board Solution,
	Board Givens
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Solution As Board,
	Givens As Board
)
```

**C++**<br />
``` C++
public:
Puzzle(
	Board^ Solution, 
	Board^ Givens
)
```

**F#**<br />
``` F#
new : 
        Solution : Board * 
        Givens : Board -> Puzzle
```


#### Parameters
&nbsp;<dl><dt>Solution</dt><dd>Type: <a href="c55d5c8a-0a52-c68c-0579-94b7d492f477">SudokuSharp.Board</a><br />A <a href="c55d5c8a-0a52-c68c-0579-94b7d492f477">Board</a> representing the solved puzzle.</dd><dt>Givens</dt><dd>Type: <a href="c55d5c8a-0a52-c68c-0579-94b7d492f477">SudokuSharp.Board</a><br />A <a href="c55d5c8a-0a52-c68c-0579-94b7d492f477">Board</a> representing the initial state of the puzzle.</dd></dl>

## See Also


#### Reference
<a href="6d06ff94-7b3d-6f83-ebf5-41184b6dcd02">Puzzle Class</a><br /><a href="6c387543-68cb-5215-cfcb-14a37c350ae8">Puzzle Overload</a><br /><a href="6eebcc1a-ea1f-9a07-5cd0-ef6a150fa20c">SudokuSharp Namespace</a><br />