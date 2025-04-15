Returns a struct containing the row and column of the currently active cell.
```
getActiveCell( workbook );
```
## Required arguments

- `workbook` _spreadsheet object_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes but ends the chain.

## Return value keys

The method returns a struct with the keys `row` and `column`.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.newXlsx();
spreadsheet
  .addRow( workbook, [ "a", "b" ] )
  .setActiveCell( workbook, 1, 2 );
result = spreadsheet.getActiveCell( workbook );// returns { row: 1, column: 2 }
```