Formats/styles the contents of a cell.
```
formatCell( workbook, format, row, column[, cellStyle] )
```
##Required arguments
- `workbook` _spreadsheet object_
- `format` _struct_: Refer to the [ColdFusion 9 SpreadsheetFormatCell docs](http://help.adobe.com/en_US/ColdFusion/9.0/CFMLRef/WSc3ff6d0ea77859461172e0811cbec22c24-6747.html) for details.
- `row` _numeric_
- `column` _numeric_

##Optional arguments
- `cellStyle`: Existing cellStyle to re-use.

##Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.formatCell( workbook,{bold="true"},1,1 );
```