Clears the formula cache and immediately re-calculates all formula cells in the specified workbook.
```
recalculateAllFormulas( workbook )
```
## Required arguments
- `workbook` _spreadsheet object_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Related

[setRecalculateFormulasOnNextOpen](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/setRecalculateFormulasOnNextOpen), [getRecalculateFormulasOnNextOpen](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/getRecalculateFormulasOnNextOpen), [setReturnCachedFormulaValues](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/setReturnCachedFormulaValues)

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.read( path );
spreadhseet.addRows( workbook, data );
spreadsheet.recalculateAllFormulas( workbook );
spreadsheet.write( workbook, path, true );
```