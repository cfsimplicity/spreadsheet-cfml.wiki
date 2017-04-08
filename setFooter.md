Adds a footer to a spreadsheet which will display when printed. Text can be provided for the left, centre and right of the footer.
```
setFooter( workbook [, leftFooter [, centerFooter [, rightFooter ] ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `leftFooter` _string_: text to place on the left hand side of the footer
- `centerFooter` _string_: text to place in the centre of the footer
- `rightFooter` _string_: text to place on the right of the footer

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setFooter( workbook=workbook, centerFooter="ACME Ltd" );
```