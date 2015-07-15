## Location
**Location** is stored internally as an integer tracking the index of the location on the board (0-81).

### Location Constructors
```c#
Location(int Column, int Row)
Location(int Index)
```

### Location Properties
```c#
int Row
int Column
int Zone
int Index
```
Both the **Index** and **Zone** are ordered from the upper left corner, moving horizontally to the right, and wrapping to the next line after the end. Thus, the first line of **Zones** are number `0,1,2`, the next line `3,4,5`, and the final line `6,7,8`.

The indices are numbered `0-8` on the first line, `9-17` on the second line, etc.

**Location**s include implicit casts both to and from **int**s. This allows swapping them with **int**s, for instance in `for` loops:

```c#
for (Location loc=0; loc<81; loc++)
 { }
```
This will cycle through every location on the board.

Or, you may cycle by accessing the predefined collection All:
```c#
foreach (Location loc in Location.All)
 { }
```

