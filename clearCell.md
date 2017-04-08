Clears the specified cell of all styles and values.
```
clearCell( workbook, row, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `row` _numeric_
- `column` _numeric_

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.clearCell( workbook,1,1 );
```