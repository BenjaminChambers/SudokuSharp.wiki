# Board.IsValid Property 
 

Returns whether this particular puzzle MAY be solved. Certain conditions are known to invalidate a puzzle, preventing the existence of a unique solution. This checks for those conditions.

**Namespace:**&nbsp;<a href="6eebcc1a-ea1f-9a07-5cd0-ef6a150fa20c">SudokuSharp</a><br />**Assembly:**&nbsp;SudokuSharp (in SudokuSharp.dll) Version: 1.6.5678.37352

## Syntax

**C#**<br />
``` C#
public bool IsValid { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsValid As Boolean
	Get
```

**C++**<br />
``` C++
public:
property bool IsValid {
	bool get ();
}
```

**F#**<br />
``` F#
member IsValid : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if this instance is valid; otherwise, `false`.

## See Also


#### Reference
<a href="c55d5c8a-0a52-c68c-0579-94b7d492f477">Board Class</a><br /><a href="6eebcc1a-ea1f-9a07-5cd0-ef6a150fa20c">SudokuSharp Namespace</a><br />