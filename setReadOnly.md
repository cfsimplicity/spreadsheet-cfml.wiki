Prevent a workbook from being edited without a password. **Only works with binary (.xls) files**
```
setReadOnly( workbook, password )
```
## Required arguments
- `workbook` _spreadsheet object_
- `password ` _string_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.setReadOnly( workbook, "secret" );
path = "C:/temp/test.xls";
spreadsheet.write( workbook, path );
```