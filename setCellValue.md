Sets the value for a cell. If the cell doesn't exist it will be created.
```
setCellValue( workbook, value, row, column[, type ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `value` _any_: value to set
- `row` _numeric_
- `column` _numeric_

## Optional arguments
- `datatype` _string_: force the value to be set as one of the following data types:
  - "blank"
  - "boolean"
  - "date"
  - "numeric"
  - "string"

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example 1
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellValue( workbook, "test", 1, 1 );
```
## Example 2 with specified data type
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellValue( workbook, "true", 1, 1, "boolean" );
```