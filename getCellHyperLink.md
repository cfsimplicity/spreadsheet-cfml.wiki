Returns the target/URL of a hyperlinked cell, or an empty string if the cell does not contain a hyperlink.
```
getCellHyperLink( workbook, row, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `row` _numeric_
- `column` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes but ends the chain.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellHyperLink( workbook, "https://github.com/", 1, 1 );
theUrl = spreadsheet.getCellHyperLink( workbook, 1, 1 );
```