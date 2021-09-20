Shifts one or more rows up or down. The contents of the shifted row or rows, including empty cells, overwrites data in the row or rows to which it is shifted.
```
shiftRows( workbook, start [, end [, offset ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `start` _numeric_: The number of the first, or only, row to shift.

## Optional arguments
- `end` _numeric_: The number of the last row to shift. If omitted the function shifts a single row.
- `offset` _numeric default=1_: The positive (down) or negative (up) number of rows to shift by. If omitted the function shifts the row down by one.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.shiftRows( workbook, 1, 1, 1 );
```