Removes the named sheet from a spreadsheet workbook.
```
removeSheet( workbook, sheetName )
```
## Required arguments
- `workbook` _spreadsheet object_
- `sheetName` _string_: the name of the sheet to remove

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.createSheet( workbook,"test" );
spreadsheet.removeSheet( workbook,"test" );
```