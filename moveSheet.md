Moves the named sheet to the specified new position.
```
moveSheet( workbook, sheetName, newPosition )
```
## Required arguments
- `workbook` _spreadsheet object_
- `sheetName` _string_: the name of the sheet to remove
- `newPosition` _integer_: the new position the sheet should appear at within the work book

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.createSheet( workbook, "test" ); // create a second sheet
spreadsheet.moveSheet( workbook, "test", 1 ); // move the new sheet so it's the first sheet in the workbook
```