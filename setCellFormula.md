Sets the formula for a cell.
```
setCellFormula( workbook, formula, row, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `formula` _string_
- `row` _numeric_
- `column` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addColumn( workbook, "1, 1" );
spreadsheet.setCellFormula( workbook, "SUM(A1:A2)", 3, 1 );
```