Formats/styles the contents of multiple cells.
```
formatCellRange( workbook, format, startRow, endRow, startColumn, endColumn )
```
## Required arguments
- `workbook` _spreadsheet object_
- `format` _struct_: See [Formatting options](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/Formatting-options) for details.
- `startRow` _numeric_
- `endRow` _numeric_
- `startColumn` _numeric_
- `endColumn` _numeric_

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.formatCellRange( workbook,{bold="true"},1,1,2,2 );
```