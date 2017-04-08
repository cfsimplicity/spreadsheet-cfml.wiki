Sets the format of the specified column to visible.
```
showColumn( workbook, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `column` _numeric_

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "a","b" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.showColumn( workbook, 2 );
```