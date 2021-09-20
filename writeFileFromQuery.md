Write a spreadsheet file to disk from a query. The query column names are included by default as a bold header row.
```
writeFileFromQuery( data, filepath [, overwrite [, addHeaderRow [, boldHeaderRow [, xmlFormat [, streamingXml [, streamingWindowSize [, ignoreQueryColumnDataTypes [, datatypes ] ] ] ] ] ] ] ] )
```
## Required arguments
- `data` _query_: the data you want to download
- `filepath` _string_: full path of the file to be written, including filename and extension

## Optional arguments
- `overwrite` _boolean default=false_: whether or not to overwrite an existing file
- `addHeaderRow` _boolean default=true_: whether to include the query column names as a header row
- `boldHeaderRow` _boolean default=true_: whether to make the header row bold
- `xmlformat` _boolean default=false_: whether to create an XML spreadsheet (.xlsx)
- `streamingXml` _boolean default=false_: whether to create a memory-efficient streaming XML spreadsheet
- `streamingWindowSize` _integer default=100_: (positive integer greater than 0) the maximum number of rows that are kept in memory at once while populating a streaming spreadsheet, before being flushed to disk.
- `ignoreQueryColumnDataTypes` _boolean default=false_: whether to ignore the query column data types (e.g. `VarChar`) and auto-detect each cell type from the value.
- `datatypes` _struct_: specify data types as keys and the columns they should apply to in your data as an array of column names or (positional) numbers. These types will override the query column types or auto-detection where possible. Possible data type keys are: `string`, `numeric`, `date`, `time`, `boolean`, `auto`. See [addRows()](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/addRows) for examples.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Example
```
spreadsheet = New spreadsheet();
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget] ] );
filepath = ExpandPath( "report.xls" );
spreadsheet.writeFileFromQuery( data, filepath, true );
```