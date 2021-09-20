Set the print footer margin. Applies to the currently active sheet by default.
```
setSheetFooterMargin( workbook, marginSize[, sheetName[, sheetNumber] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `marginSize` _numeric_: size in inches

## Optional arguments
- `sheetName` _string_: the name of the sheet to apply the orientation mode to
OR
- `sheetNumber` _numeric_: the number (1 based, not zero-based) of the sheet to apply the orientation mode to

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.createSheet( workbook, "test" );
spreadsheet.setSheetFooterMargin( workbook, 1.5 );
```