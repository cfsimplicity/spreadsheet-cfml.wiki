Determines whether or not a file is a binary or xml spreadsheet.

```
isSpreadsheetFile( path )
```

## Required arguments
- `path` _string_: full path to the file to check

## Example
```
spreadsheet = New Spreadsheet();
filepath = ExpandPath( "report.xls" );
result = spreadsheet.isSpreadsheetFile( filepath );
```