Provides a quick way of downloading a spreadsheet to the browser by passing in a query and a filename. The query column names are included by default as a bold header row.
```
downloadFileFromQuery( data, filename[, addHeaderRow [, boldHeaderRow [, xmlFormat [, contentType [, streamingXml [, streamingWindowSize [, ignoreQueryColumnDataTypes [, datatypes ] ] ] ] ] ] ] ] )
```
## Required arguments
- `data` _query_: the data you want to download
- `filename` _string_: name of the file to download, without the file extension

## Optional arguments
- `addHeaderRow` _boolean default=true_: whether to include the query column names as a header row
- `boldHeaderRow` _boolean default=true_: whether to make the header row bold
- `xmlFormat` _boolean default=false_: whether to create an XML spreadsheet (.xlsx)
- `contentType` _string default="application/msexcel" OR "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"_: specify if you wish, otherwise an appropriate MIME type for the spreadsheet will be used
- `streamingXml` _boolean default=false_: whether to create a memory-efficient streaming XML spreadsheet
- `streamingWindowSize` _integer default=100_: (positive integer greater than 0) the maximum number of rows that are kept in memory at once while populating a streaming spreadsheet, before being flushed to disk.
- `ignoreQueryColumnDataTypes` _boolean default=false_: whether to ignore the query column data types (e.g. `VarChar`) and auto-detect each cell type from the value.
- `datatypes` _struct_: specify data types as keys and the columns they should apply to in your data as an array of column names or (positional) numbers. These types will override the query column types or auto-detection where possible. Possible data type keys are: `string`, `numeric`, `date`, `time`, `boolean`, `auto`. See [addRows()](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/addRows) for examples.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Example
```
spreadsheet = New spreadsheet();
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
filename = "report";
spreadsheet.downloadFileFromQuery( data,filename );
```