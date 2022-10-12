Returns a new dataValidation object to be applied to a workbook.
```
newDataValidation()
```
## Notes
- DataValidations allow you restrict the values which can be entered in specific cells, typically via a drop-down UI.
- The allowed values can be specified as an array, or can be pulled from existing cells in the same or a different sheet in the workbook.
- The object allows you to customize the error box which pops up when invalid values are entered.
- The drop-down UI is optional.
- DataValidations are created using a "builder" syntax (see examples below).
- You can apply the validation object either by passing in the workbook to the `addToWorkbook()` builder method, or by returning the new DataValidation object and passing it to the library's [addDataValidation()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/addDataValidation) method.

## Examples
### Example 1: passing in allowed values
```
wb = spreadsheet.newXls();
spreadsheet.newDataValidation()
  .onCells( "A1:B1" )
  .withValues( [ "London", "Paris", "New York" ] )
  .addToWorkbook( wb );
```
### Example 2: using values from other cells in the same sheet
```
wb = spreadsheet.newXls();
// the first column will contain the allowed values
spreadsheet.addColumn( wb, [ "London", "Paris", "New York" ] );
spreadsheet.newDataValidation()
  .onCells( "B1:C1" )
  .withValuesFromCells( "A1:A3" )
  .addToWorkbook( wb );
```
### Example 3: using values from other cells in a different sheet
```
wb = spreadsheet.newXls();
// create a sheet with the valid values in the first column
spreadsheet.createSheet( wb, "cities" );
spreadsheet.setActiveSheetNumber( wb, 2 );
spreadsheet.addColumn( wb, [ "London", "Paris", "New York" ] );
// create and apply the dataValidation object to the first sheet
spreadsheet.setActiveSheetNumber( wb, 1 );
spreadsheet.newDataValidation()
  .onCells( "A1:B1" )
  .withValuesFromSheetName( "cities" )
  .withValuesFromCells( "A1:A3" )
  .addToWorkbook( wb );
```
### Example 4: using a custom error message
```
wb = spreadsheet.newXls();
spreadsheet.newDataValidation()
  .onCells( "A1:B1" )
  .withValues( [ "London", "Paris", "New York" ] )
  .withErrorTitle( "City not allowed" )
  .withErrorMessage( "Please choose from the list of allowed cities" )
  .addToWorkbook( wb );
```
### Example 5: omitting the drop-down UI
```
wb = spreadsheet.newXls();
spreadsheet.newDataValidation()
  .onCells( "A1:B1" )
  .withValues( [ "London", "Paris", "New York" ] )
  .withNoDropdownArrow()
  .addToWorkbook( wb );
```