Formats/styles the contents of multiple columns.
```
formatColumns( workbook, format, range )
```
##Required arguments
- `workbook` _spreadsheet object_
- `format` _struct_: Refer to the [ColdFusion 9 SpreadsheetFormatCell docs](http://help.adobe.com/en_US/ColdFusion/9.0/CFMLRef/WSc3ff6d0ea77859461172e0811cbec22c24-6747.html) for details.
- `range` _string_: a comma-delimited list of ranges.Each value can be either a single number or a range of numbers with a hyphen, e.g. "1,2-5"

##Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.formatColumns( workbook,{bold="true"},"1-2" );
```