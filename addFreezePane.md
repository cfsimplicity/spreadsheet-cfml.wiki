Locks or freezes rows or columns so that they remain visible when scrolling.
```
addFreezePane( workbook, freezeColumn, freezeRow[, leftmostColumn [, topRow ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `freezeColumn` _numeric_: the number of the column to lock/freeze
- `freezeRow` _numeric_: the number of the row to lock/freeze

## Optional arguments
- `leftmostColumn` _numeric_: left column to be visible in the right pane
- `topRow` _numeric_: top row to be visible in the bottom pane

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.
## Notes
Use 0 for `freezeColumn` or `freezeRow` if you don't want a column or row to be locked.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
//Freezes the header row only
spreadsheet.addFreezePane( workbook,0,1 );
```