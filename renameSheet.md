Changes the name of the sheet specified by number to the given name.
```
renameSheet( workbook, sheetName, sheetNumber )
```
## Required arguments
- `workbook` _spreadsheet object_
- `sheetName` _string_: the new name to give the sheet. Must not be the name of an existing sheet.
- `sheetNumber` _numeric_: the number of the sheet to rename

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Note
Will throw an exception if you try to rename to an existing sheet name.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new(); // creates "sheet1" by default
spreadsheet.createSheet( workbook,"sheet2" );
spreadsheet.renameSheet( workbook,"sheetTwo",2 );
```