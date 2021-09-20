Determines whether or not a variable is a binary or xml workbook object.

```
isSpreadsheetObject( object )
```

## Required arguments
- `object` _any_: the variable to test.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Example
```
spreadsheet = New Spreadsheet();
result = spreadsheet.isSpreadsheetObject( myVariable );
```