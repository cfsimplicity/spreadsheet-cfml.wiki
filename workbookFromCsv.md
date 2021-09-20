Returns a workbook object from a csv string or a file containing one.
```
workbookFromCsv( csv, filepath[, firstRowIsHeader[, boldHeaderRow[, trim [, xmlFormat[, delimiter ] ] ] ] ] )
```
## Required arguments
- `csv` _string_: the data in CSV format **OR**
- `filepath` _string_: full filesystem path of a file containing CSV data

## Optional arguments
- `firstRowIsHeader` _boolean default=false_: whether the first line of the CSV contains the column names to use in the query
- `boldHeaderRow` _boolean default=true_: whether to make the header row bold
- `trim` _boolean default=true_: whether white space should be removed from the beginning and end of the CSV string 
- `xmlformat` _boolean default=false_: whether to create an XML spreadsheet (.xlsx)
- `delimiter` _string default=","_: the _single_ delimiter used in the CSV to separate the fields. For tab delimited data, use `\t` or `tab` or `#Chr( 9 )#`.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes, using `spreadsheet.newChainable().fromCsv()`.

## Example
```
spreadsheet = New spreadsheet();
savecontent variable="csv"{
  WriteOutput( '
Name,Phone
"Frumpo McNugget",12345
' );
};
spreadsheetObject = spreadsheet.workbookFromCsv( csv=csv, firstRowIsHeader=true );
```