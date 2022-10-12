Adds a [dataValidation object](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/newDataValidation) to the a workbook's currently active sheet.
```
addDataValidation( workbook, dataValidation )
```

## Required arguments
- `workbook` _spreadsheet object_
- `dataValidation` _dataValidation object_: built with [newDataValidation()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/newDataValidation)

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.


## Examples
```
dv = spreadsheet.newDataValidation()
  .onCells( "A1:B1" )
  .withValues( [ "London", "New York", "Paris" );
wb = spreadsheet.newXls();
spreadsheet.addDataValidation( wb, dv );
```