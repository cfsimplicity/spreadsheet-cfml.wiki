Adds lines between all rows and columns of the currently active sheet when printed.
```
addPrintGridlines( workbook )
```
## Required arguments
- `workbook` _spreadsheet object_

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.addPrintGridlines( workbook );
```