Sets the active sheet (the one operations are carried out on) to the sheet specified by name or number.
```
setActiveSheet( workbook, sheetName )
```
or
```
setActiveSheet( workbook, sheetNumber )
```
## Required arguments
- `workbook` _spreadsheet object_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new(); // creates "sheet1" by default
spreadsheet.createSheet( workbook,"sheet2" );
spreadsheet.createSheet( workbook,"sheet3" );
spreadsheet.setActiveSheet( workbook,"sheet2" );
```