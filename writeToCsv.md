Write a spreadsheet object to a CSV file.
```
writeToCsv( workbook, filepath [, overwrite [, delimiter, [ includeHeaderRow, [ headerRow ] ] ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `filepath` _string_: the absolute path of the CSV file to be written.

## Optional arguments
- `overwrite` _boolean default=false_: whether to overwrite an existing file
- `delimiter` _string default=","_: the _single_ delimiter used in the CSV to separate the fields. For tab delimited data, use `\t` or `tab` or `#Chr( 9 )#`.
- `includeHeaderRow` _boolean default=true_: whether to include the sheet header row in the CSV.
- `headerRow` _numeric default=1_: the sheet's header row

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Examples
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
path = "C:/temp/test.csv";
spreadsheet.writeToCsv( workbook, path );
```