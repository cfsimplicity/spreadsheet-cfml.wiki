Returns a new spreadsheet workbook object in binary or XML format.
```
new( [sheetName [, xmlFormat [, streamingXml [, streamingWindowSize  ] ] ] ] )
```
## Optional arguments
- `sheetName` _string_: name to give the default sheet in the new workbook.
- `xmlFormat` _boolean default=false_: whether the format for the new workbook should be Excel 2007 XML (".xlsx").
- `streamingXml` _boolean default=false_: whether to create a memory-efficient [streaming XML](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/newStreamingXlsx) spreadsheet
- `streamingWindowSize` _integer_: (positive integer greater than 0) the maximum number of rows that are kept in memory at once while populating a streaming spreadsheet, before being flushed to disk.

## Workbook formats
By default a "binary" or ".xls" workbook object will be returned. From version 4.0 if you wish this method to always return an XML (or ".xlsx") workbook without having to specify `xmlFormat=true`, you can use the [setDefaultWorkbookFormat()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/setDefaultWorkbookFormat) configuration option. Alternatively you can use [newXlsx()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/newXlsx).

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
```