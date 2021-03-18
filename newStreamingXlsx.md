_(Version 2+)_

Returns a new XML spreadsheet workbook object which uses the memory-efficient [SXSSF streaming format](https://poi.apache.org/components/spreadsheet/how-to.html#sxssf) while being populated.
```
newStreamingXlsx( [sheetName [, streamingWindowSize] ] );
```
## Optional arguments
- `sheetName` _string_: name to give the default sheet in the new workbook.
- `streamingWindowSize` _integer default=100_: (positive integer greater than 0) the maximum number of rows that are kept in memory at once while populating the sheet, before being flushed to disk.

## Important note
SXSSF is memory efficient because rows are transferred from memory to disk once the window size has been exceeded. Rows that have been transferred to disk can no longer be accessed, which means _they cannot be changed_. Therefore you are likely to get an error if you try to use a method such as `setRowHeight()`. If you need to change rows that have already been added to a workbook, use the [XLSX format](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/newXlsx) instead.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.newStreamingXlsx( streamingWindowSize=10 );
```