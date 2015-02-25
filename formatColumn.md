Formats/styles the contents of a single column.
```
formatColumn( workbook, format, column )
```
##Required arguments
- `workbook` _spreadsheet object_
- `format` _struct_: Refer to the [ColdFusion 9 SpreadsheetFormatCell docs](http://help.adobe.com/en_US/ColdFusion/9.0/CFMLRef/WSc3ff6d0ea77859461172e0811cbec22c24-6747.html) for details.
- `column` _numeric_

##Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.formatColumn( workbook,{bold="true"},1 );
```