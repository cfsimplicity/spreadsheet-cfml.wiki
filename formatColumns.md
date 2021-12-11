Formats/styles the contents of multiple columns.
```
formatColumns( workbook, format, range[, overwriteCurrentStyle [, cellStyle  ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `format` _struct_: See [Formatting options](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/Formatting-options) for details. Optional if `cellStyle` supplied.
- `range` _string_: a comma-delimited list of ranges. Each value can be either a single number, a range of numbers with a hyphen, e.g. "1,2-5", or an open-ended range, e.g. "2-" (meaning all starting from 2).
## Optional arguments
- `overwriteCurrentStyle` _boolean default=true_: for performance/efficiency reasons all of the existing styles will be completely overwritten when using this method. To preserve existing formatting properties other than the ones being changed, set this flag to `false`, but please note that _this should only be used when formatting a limited number of cells_ (you may run into errors if applied to too many cells).
- `cellStyle` _POI CellStyle object_: an existing cellStyle object containing the desired formatting options. See [createCellStyle()](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/createCellStyle).

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.formatColumns( workbook,{bold="true"},"1-2" );
```