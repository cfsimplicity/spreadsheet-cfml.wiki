For the current spreadsheet library instance, sets the default type of workbook returned by the [new()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/new) method.

```
setDefaultWorkbookFormat( format )
```
## Required arguments
- `format` _string_: one of the following: `binary`, `xls`, `xml`, `xlsx`.

## Example
```
spreadsheet = New spreadsheet();
spreadsheet.setDefaultWorkbookFormat( "xml" );
workbook = spreadsheet.new(); //returns an "xlsx" workbook object
```