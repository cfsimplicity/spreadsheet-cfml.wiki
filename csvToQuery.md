Return a CFML query object from CSV data (either a string or a file containing CSV data).
```
csvToQuery( csv[, firstRowIsHeader[, trim[, delimiter ] ] ] )
```
```
csvToQuery( filepath[, firstRowIsHeader[, trim[, delimiter ] ] ] )
```
## Required arguments
- `csv` _string_: the data in CSV format **OR**
- `filepath` _string_: full file system path of a file containing CSV data

## Optional arguments
- `firstRowIsHeader` _boolean default=false_: whether the first line of the CSV contains the column names to use in the query
- `trim` _boolean default=true_: whether white space should be removed from the beginning and end of the CSV string (usually desirable to prevent blank rows being added to the end of the query)
- `delimiter` _string default=","_: the _single_ delimiter used in the CSV to separate the fields

## Example
```
spreadsheet = New spreadsheet();
savecontent variable="csv"{
  WriteOutput( '
Name,Phone
"Frumpo McNugget",12345
' );
};
data = spreadsheet.csvToQuery( csv=csv, firstRowIsHeader=true );
```