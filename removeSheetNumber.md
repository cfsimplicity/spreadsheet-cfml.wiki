Removes a sheet specified by number from a spreadsheet workbook.
```
removeSheetNumber( workbook, sheetNumber )
```
## Required arguments
- `workbook` _spreadsheet object_
- `sheetNumber` _numeric_: the number of the sheet to remove

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new(); //creates "sheet1" by default
spreadsheet.createSheet( workbook,"sheet2" );
spreadsheet.removeSheet( workbook,2 );
```