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

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Note
Headers can include [formatting codes](https://poi.apache.org/apidocs/dev/org/apache/poi/xssf/usermodel/extensions/XSSFHeaderFooter.html) allowing styles and dynamic values such as page numbers to be used in headers.

## Example 1
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setHeader( workbook=workbook, centerHeader="ACME Ltd" );
```
## Example 2
```
spreadsheet.setHeader( workbook=workbook, rightHeader="Page &P of &N" ); // Page 1 of 1 will be printed in the right hand header
```