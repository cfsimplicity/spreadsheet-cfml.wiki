Returns a workbook object from a query. The query column names are included by default as a bold header row.
```
workbookFromQuery( data [, addHeaderRow [, boldHeaderRow [, xmlFormat [, streamingXml [, streamingWindowSize [, ignoreQueryColumnDataTypes ] ] ] ] ] ] )
```
## Required arguments
- `data` query: the data you want to download

## Optional arguments
- `addHeaderRow` _boolean default=true_: whether to include the query column names as a header row
- `boldHeaderRow` _boolean default=true_: whether to make the header row bold
- `xmlformat` _boolean default=false_: whether to create an XML spreadsheet (.xlsx)
- _(Version 2+)_`streamingXml` _boolean default=false_: whether to create a memory-efficient streaming XML spreadsheet
- _(Version 2+)_`streamingWindowSize` _integer default=100_: (positive integer greater than 0) the maximum number of rows that are kept in memory at once while populating a streaming spreadsheet, before being flushed to disk.
- `ignoreQueryColumnDataTypes` _boolean default=false_: whether to ignore the query column data types (e.g. `VarChar`) and auto-detect each cell type from the value.

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
spreadsheetObject = spreadsheet.workbookFromQuery( data );
```