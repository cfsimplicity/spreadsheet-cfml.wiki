Convert a query to a CSV string.
```
queryToCsv( query[, includeHeaderRow[, delimiter ] ] )
```
## Required arguments
- `query` _query_

## Optional arguments
- `includeHeaderRow` _boolean default=false_: whether the query columns should be included as the first row of the CSV
- `delimiter` _string default=","_: the _single_ delimiter used in the CSV to separate the fields. For tab delimited data, use `\t` or `tab` or `#Chr( 9 )#`.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Examples
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
csv = spreadsheet.queryToCsv( data );
```