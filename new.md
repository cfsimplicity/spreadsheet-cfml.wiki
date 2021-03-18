Returns a new spreadsheet workbook object in binary or XML format.
```
new( [sheetName [, xmlFormat [, streamingXml [, streamingWindowSize  ] ] ] ] )
```
## Optional arguments
- `sheetName` _string_: name to give the default sheet in the new workbook.
- `xmlFormat` _boolean default=false_: whether the format for the new workbook should be Excel 2007 XML (".xlsx").
- _(Version 2+)_`streamingXml` _boolean default=false_: whether to create a memory-efficient [streaming XML](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/newStreamingXlsx) spreadsheet
- _(Version 2+)_`streamingWindowSize` _integer_: (positive integer greater than 0) the maximum number of rows that are kept in memory at once while populating a streaming spreadsheet, before being flushed to disk.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
```