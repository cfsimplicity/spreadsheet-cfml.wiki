Reads a spreadsheet file into a spreadsheet object or a query.
```
read( src[, format, columns, columnNames, headerRow, rows, sheetName, includeHeaderRow, includeBlankRows ] )
```
or
```
read( src[, format, columns, columnNames, headerRow, rows, sheetNumber, includeHeaderRow, includeBlankRows ] )
```
(Note: `columns`, `columnNames` and `rows` have no effect at the moment.)

##Required arguments
- `src` string: full path to the file to read

##Optional arguments
- `format` string: currently only "query" supported. If omitted, returns a spreadsheet object
- `headerRow` numeric: specify which row is the header to be used for the query column names
- `sheetName` string: name of the sheet to read
 OR
- `sheetNumber` numeric default=1: number of the sheet to read (1 based, not zero-based)
- `includeHeaderRow` boolean default=false: whether to include the header row from the spreadsheet (NB: the default is the opposite to Adobe ColdFusion 9, which is `excludeHeaderRow=false`). 
- `includeBlankRows` boolean default=false: whether to include blank rows from the spreadsheet in the query data set. By default blank rows are suppressed.

##Examples
###Read a spreadsheet file into a query
```
spreadsheet = New spreadsheet();
filepath = ExpandPath( "report.xls" );
myQuery = spreadsheet.read( src=filepath,format="query" );
```
###Read a spreadsheet file into a spreadsheet object
```
spreadsheet = New spreadsheet();
filepath = ExpandPath( "report.xls" );
mySpreadSheetObject = spreadsheet.read( filepath );
```