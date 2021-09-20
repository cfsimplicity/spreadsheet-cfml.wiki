Gets the width of a column in the currently active sheet as the number of "character widths", where the reference character is normally `0` in the workbook's default font. NB: the default fonts may differ between XLS and XLSX formats.
```
getColumnWidth( workbook, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `column` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes but ends the chain.

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.setColumnWidth( workbook, 1, 50 );
columnOneWidth = spreadsheet.getColumnWidth( workbook, 1 ); //50
```