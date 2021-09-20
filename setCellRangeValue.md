Sets the same value to a range of cells. If the cells don't exist they will be created.
```
setCellRangeValue( workbook, value, startRow, endRow, startColumn, endColumn )
```
## Required arguments
- `workbook` _spreadsheet object_
- `value` _any_: value to set
- `startRow` _numeric_
- `endRow` _numeric_
- `startColumn` _numeric_
- `endColumn` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellRangeValue( workbook, "The same in all cells", 1, 2, 1, 1 );
```