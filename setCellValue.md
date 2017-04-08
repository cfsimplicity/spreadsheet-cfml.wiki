Sets the value for a cell. If the cell doesn't exist it will be created.
```
setCellValue( workbook, value, row, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `value` _any_: value to set
- `row` _numeric_
- `column` _numeric_

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellValue( workbook, "test", 1, 1 );
```