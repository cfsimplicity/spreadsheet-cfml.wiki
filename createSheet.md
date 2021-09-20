Creates a new sheet within a spreadsheet workbook.
```
createSheet( workbook[, sheetName [, overwrite ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `sheetName` _string_: the name of the new sheet to create. If omitted a unique name is generated.
- `overwrite` _boolean default=false_: whether to replace an existing sheet with the same name.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.createSheet( workbook,"New" );
```