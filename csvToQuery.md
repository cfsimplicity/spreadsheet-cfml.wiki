Returns a CFML query object from CSV data (either a string or a file containing CSV data).
```
csvToQuery( csv, filepath[, firstRowIsHeader[, trim[, delimiter[, queryColumnNames[, queryColumnTypes[, makeColumnNamesSafe ] ] ] ] ] ] )
```
NOTE: If you are reading from a large CSV file you should consider using [readCsv()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/readCsv) which is much less memory/CPU intensive.

## Required arguments
- `csv` _string_: the data in CSV format **OR**
- `filepath` _string_: full file system path of a file containing CSV data

## Optional arguments
- `firstRowIsHeader` _boolean default=false_: whether the first line of the CSV contains the column names to use in the query
- `trim` _boolean default=true_: whether white space should be removed from the beginning and end of the CSV string (usually desirable to prevent blank rows being added to the end of the query)
- `delimiter` _string default=","_: the _single_ delimiter used in the CSV to separate the fields. For tab delimited data, use `\t` or `tab` or `#Chr( 9 )#`.
- `queryColumnNames` _array_: the names to use for the query columns in the order the columns appear in the spreadsheet. Note that specifying `queryColumnNames` overrides the use of `firstRowIsHeader`.
- `queryColumnTypes` _string_ or _struct_: the column types to use in the generated query (see below for details).
- `makeColumnNamesSafe ` _boolean default=false_: ensure that the CSV column names are safe for use in the resulting query (duplicate free and valid CFML variable names).

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Specifying query column types
If you wish to specify column types for the query you can use the optional `queryColumnTypes` argument in one of four ways:

1. Pass the _list_ of types you want in exactly the same way as you would with the CFML function [QueryNew()](https://cfdocs.org/querynew)
2. Pass a _single_ type to apply to all columns. Normally you would specify `VARCHAR`.
3. Specify `auto` to have the types auto-detected from the values in each spreadsheet column. If they are all one type, that will be used. If they are mixed, `VARCHAR` will be used. Blank cells are ignored. Note that auto-detection only supports the following types: `VARCHAR`, `DOUBLE` (numeric values) and `TIMESTAMP` (date or datetime values). Any other types will be set to `VARCHAR`. Be aware also that this option has a _performance overhead_ which may be significant on large sheets.
4. Pass a _struct_ which maps each column name to the desired type. Use the column name as they key and the type as the value (see example below). The names/values don't have to be in the same order as they appear in the sheet. Note that you _must_ also either set `firstRowIsHeader` to true, or supply the `queryColumnNames` argument (see above). If a header/column is not found in the struct its type will default to `VARCHAR`.

## Related
[queryToCsv()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/queryToCsv), [readCsv()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/readCsv), [writeCsv()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/writeCsv)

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
### Convert a csv into a query and specify the column types as a struct
```
savecontent variable="csv"{
  WriteOutput( '
Name,Phone
"Frumpo McNugget",12345
' );
};
columnTypes = { "Name": "VARCHAR", "Phone": "INTEGER" };
query = spreadsheet.csvToQuery( csv=csv, queryColumnTypes=columnTypes );
```