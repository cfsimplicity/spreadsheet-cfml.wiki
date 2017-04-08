Returns a new XML spreadsheet workbook object.
```
newXlsx( [sheetName] );
```
## Optional arguments
- `sheetName` _string_: name to give the default sheet in the new workbook.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.newXlsx();
```