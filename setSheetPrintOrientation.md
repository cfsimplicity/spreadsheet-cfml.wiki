Set the print orientation of a sheet to landscape or portrait. Applies to the currently active sheet by default.
```
setSheetPrintOrientation( workbook, mode[, sheetName[, sheetNumber] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `mode` _string_: either "landscape" or "portrait"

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
spreadsheet.setSheetPrintOrientation( workbook, "landscape", "test" );
```