Write a spreadsheet object to a file.
```
write( workbook, filepath[, overwrite, password ] )
```
##Required arguments
- `workbook` _spreadsheet object_
- `filepath` _string_: the absolute path of the file to be written.

##Optional arguments
- `overwrite` _boolean default=false_: whether to overwrite an existing file
- `password` _string_: if supplied the file will be encrypted and require the password to be opened.
 - **Password-protection only works with XML format (.xlsx) spreadsheets.**
 - Not all spreadsheet programs support the encryption used.

##Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
path = "C:/temp/test.xls";
spreadsheet.write( workbook,path );
```