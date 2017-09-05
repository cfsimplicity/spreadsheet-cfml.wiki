Returns the number of rows in the currently active or specified sheet, including any blank rows.
```
getRowCount( workbook [, sheetNameOrNumber ] )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `sheetNameOrNumber ` _string_ OR _numeric_: the name or number of the sheet within the workbook to operate on. If you omit this argument, the currently active sheet will be used.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addRow( workbook, "A1" );
spreadsheet.addRow( workbook, "B1" );
spreadsheet.addRow( workbook, "C1" );
numberOfRows = spreadsheet.getRowCount( workbook );//returns 3;
```