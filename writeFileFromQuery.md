Write a spreadsheet file to disk from a query. The query column names are included by default as a bold header row.
```
writeFileFromQuery( data, filepath [, overwrite [, addHeaderRow [, boldHeaderRow [, xmlFormat ] ] ] ] )
```
## Required arguments
- `data` _query_: the data you want to download
- `filepath` _string_: full path of the file to be written, including filename and extension

## Optional arguments
- `overwrite` _boolean default=false_: whether or not to overwrite an existing file
- `addHeaderRow` _boolean default=true_: whether to include the query column names as a header row
- `boldHeaderRow` _boolean default=true_: whether to make the header row bold
- `xmlformat` _boolean default=false_: whether to create an XML spreadsheet (.xlsx)

## Example
```
spreadsheet = New spreadsheet();
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget] ] );
filepath = ExpandPath( "report.xls" );
spreadsheet.writeFileFromQuery( data, filepath, true );
```