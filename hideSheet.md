Hides the specified sheet from the UI. If a sheet name or number is not specified, the currently active sheet will be hidden.
```
hideSheet( workbook[, sheetName[, sheetNumber] ] )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `sheetName` _string_: the name of the sheet to hide
OR
- `sheetNumber` _numeric_: the number (1 based, not zero-based) of the sheet to hide

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Note
* Your spreadsheet must have at least one visible sheet. In other words, this function will not work on the last visible sheet.

## Example
```
spreadsheet = New spreadsheet.spreadsheet()
data = [ [ "a", "b" ], [ "c", "d" ] ]
path = ExpandPath( "test.xlsx" )
workbook = spreadsheet.newXlsx( "SheetToHide" )
spreadsheet.addRows( workbook, data )
  .createSheet( workbook, "SheetToShow" )
  .hideSheet( workbook, "SheetToHide" )
  .write( workbook, path, true )
```