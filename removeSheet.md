Removes the named sheet from a spreadsheet workbook.
```
removeSheet( workbook, sheetName )
```
## Required arguments
- `workbook` _spreadsheet object_
- `sheetName` _string_: the name of the sheet to remove

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.createSheet( workbook,"test" );
spreadsheet.removeSheet( workbook,"test" );
```