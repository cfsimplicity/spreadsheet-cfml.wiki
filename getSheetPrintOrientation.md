Returns the print orientation of the currently active or specified sheet.
```
getSheetPrintOrientation( workbook, [, sheetName[, sheetNumber] ] )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `sheetName` _string_: the name of the sheet
OR
- `sheetNumber` _numeric_: the number (1 based, not zero-based) of the sheet

## Return value

_string_: either "portrait" or "landscape"

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.createSheet( workbook, "test" );
result = spreadsheet.getSheetPrintOrientation( workbook, "test" );
```