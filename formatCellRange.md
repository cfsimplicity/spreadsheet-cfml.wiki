Formats/styles the contents of multiple cells.
```
formatCellRange( workbook, format, startRow, endRow, startColumn, endColumn )
```
##Required arguments
- `workbook` _spreadsheet object_
- `format` _struct_: Refer to the [ColdFusion 9 SpreadsheetFormatCell docs](http://help.adobe.com/en_US/ColdFusion/9.0/CFMLRef/WSc3ff6d0ea77859461172e0811cbec22c24-6747.html) for details.
- `startRow` _numeric_
- `endRow` _numeric_
- `startColumn` _numeric_
- `endColumn` _numeric_

##Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.formatCellRange( workbook,{bold="true"},1,1,2,2 );
```