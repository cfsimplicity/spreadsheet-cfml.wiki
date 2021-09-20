Removes gridlines between all rows and columns of the currently active sheet when printed.
```
removePrintGridlines( workbook )
```
## Required arguments
- `workbook` _spreadsheet object_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.addPrintGridlines( workbook );
// Actually, changed my mind...
spreadsheet.removePrintGridlines( workbook );
```