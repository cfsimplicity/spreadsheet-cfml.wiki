Adds a header to a spreadsheet which will display when printed. Text can be provided for the left, centre and right of the header.
```
setHeader( workbook [, leftHeader [, centerHeader [, rightHeader ] ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `leftHeader` _string_: text to place on the left hand side of the header.
- `centerHeader` _string_: text to place in the centre of the header.
- `rightHeader` _string_: text to place on the right of the header.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setHeader( workbook=workbook, centerHeader="ACME Ltd" );
```