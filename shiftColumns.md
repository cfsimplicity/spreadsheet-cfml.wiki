Shifts one or more columns to the left or right. The contents of the shifted column or columns, including empty cells, overwrites data in the column or columns to which it is shifted.
```
shiftColumns( workbook, start [, end [, offset ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `start` _numeric_: The number of the first, or only, column to shift.

## Optional arguments
- `end` _numeric_: The number of the last column to shift. If omitted the function shifts a single column.
- `offset` _numeric default=1_: The positive (right) or negative (left) number of columns to shift by. If omitted the function shifts the column right by one.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addColumn( workbook,"a,b" );
spreadsheet.addColumn( workbook, "c,d" );
spreadsheet.shiftColumns( workbook, 1, 1, 1 );
```