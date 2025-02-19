Write a spreadsheet object to a file.
```
write( workbook, filepath [, overwrite [, password [, algorithm ] ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `filepath` _string_: the absolute path of the file to be written.

## Optional arguments
- `overwrite` _boolean default=false_: whether to overwrite an existing file
- `password` _string_: if supplied the file will be encrypted and require the password to be opened.
  - **Password-protection only works with XML format (.xlsx) spreadsheets, and is not available in Adobe ColdFusion**
- `algorithm` _string default="agile"_: algorithm/mode to use when encrypting a file. Possible values are _agile_, _standard_ or _binaryRC4_
  - **The available algorithms are not universally supported by spreadsheet software.** You may find encrypted files cannot be opened depending on which algorithm you use to encrypt and which program you use to open the file.
  - Note that _binaryRC4_ is apparently [regarded as not very secure](http://blogs.msdn.com/b/david_leblanc/archive/2010/04/16/don-t-use-office-rc4-encryption-really-just-don-t-do-it.aspx).

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Examples
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
path = "C:/temp/test.xls";
spreadsheet.write( workbook, path );
```
### Write a password protected file
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data=data, xmlFormat=true);
path = "C:/temp/test.xlsx";
spreadsheet.write( workbook, path, "secret" );
```