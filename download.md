Download an existing workbook object.
```
downloadFileFromQuery( workbook, filename[, contentType ] )
```
##Required arguments
- `workbook` _spreadsheet object_: the workbook you want to download
- `filename` _string_: name of the file to download, without the file extension

##Optional arguments
- `contentType` _string default="application/msexcel" OR "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"_: specify to override if you wish, otherwise an appropriate MIME type for the spreadsheet will be used

##Example
```
spreadsheet = New spreadsheet();
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
workbook = spreadsheet.workbookFromQuery( data );
filename = "report";
spreadsheet.download( workbook,filename );
```