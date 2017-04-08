Returns a new spreadsheet workbook object in binary or XML format.
```
new( [sheetName[ , xmlFormat] ] )
```
## Optional arguments
- `sheetName` _string_: name to give the default sheet in the new workbook.
- `xmlFormat` _boolean_: whether the format for the new workbook should be Excel 2007 XML (".xlsx").

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
```