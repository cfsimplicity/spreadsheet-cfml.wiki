Formats/styles the contents of multiple cells.
```
formatCellRange( workbook, format, startRow, endRow, startColumn, endColumn[, overwriteCurrentStyle [, cellStyle  ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `format` _struct_: See [Formatting options](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/Formatting-options) for details. Optional if `cellStyle` supplied.
- `startRow` _numeric_
- `endRow` _numeric_
- `startColumn` _numeric_
- `endColumn` _numeric_
## Optional arguments
- `overwriteCurrentStyle` _boolean default=true_: for performance/efficiency reasons all of the existing styles will be completely overwritten when using this method. To preserve existing formatting properties other than the ones being changed, set this flag to `false`, but please note that _this should only be used when formatting a limited number of cells_ (you may run into errors if applied to too many cells).
- `cellStyle` _POI CellStyle object_: an existing cellStyle object containing the desired formatting options. See [createCellStyle()](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/createCellStyle).

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.formatCellRange( workbook,{bold="true"},1,1,2,2 );
```