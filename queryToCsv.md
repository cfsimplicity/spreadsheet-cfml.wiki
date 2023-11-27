**Deprecated**: from version 3.12.0 use [writeCsv()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/writeCsv) which has many more options

Convert a query to a CSV string.

```
queryToCsv( query[, includeHeaderRow[, delimiter[, threads ] ] ] )
```
## Required arguments
- `query` _query_

## Optional arguments
- `includeHeaderRow` _boolean default=false_: whether the query columns should be included as the first row of the CSV
- `delimiter` _string default=","_: the _single_ delimiter used in the CSV to separate the fields. For tab delimited data, use `\t` or `tab` or `#Chr( 9 )#`.
- `threads` _numeric default=1_: the number of CPU threads to run in parallel (only supported in Lucee and ColdFusion 2021+). WARNING: running 2 or more parallel threads can cause unexpected results. In particular **rows are likely to be assembled out of order**. System crashes are also possible so **use this option with care**!

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Examples
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
csv = spreadsheet.queryToCsv( data );
```