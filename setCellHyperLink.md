Adds a hyperlink to a cell. If the cell doesn't exist it will be created.
```
setCellHyperLink( workbook, link, row, column[, cellValue[, type,[ format,[ tooltip ] ] ] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `link` _string_: the URL or target of the hyperlink
- `row` _numeric_
- `column` _numeric_

## Optional arguments
- `cellValue` _any_ value to set in the cell which will be hyperlinked
- `type` _string default="URL"_: the type of hyperlink. Possible values: `URL`, `Email`, `File` (local file), `Document` (i.e. another part of the spreadsheet)
- `format` _struct OR cellStyle object default=`{ color: "BLUE", underline: true }`_: See [formatting options](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/Formatting-options)
- `tooltip` _string_: Text to appear when hovering over the hyperlink (NB: _XLSX only and may not be supported by all spreadsheet software_)

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example 1 external URL
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellHyperLink( workbook, "https://github.com/", 1, 1 );
```
## Example 2 link to a local file
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellHyperLink( workbook, "anotherSpreadsheet.xls", 1, 1 );
```
## Example 3 link to another cell in the same workbook
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellValue( workbook, "Please link to me", 1, 1 );
spreadsheet.setCellHyperLink( workbook, "'Sheet1'!A1", 2, 1, "OK I will" );
```