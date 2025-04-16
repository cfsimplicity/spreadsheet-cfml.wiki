Set a flag to force all formulas to be recalculated the next time the spreadsheet file is opened (in Excel etc).
```
setRecalculateFormulasOnNextOpen( workbook[, value ] )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `value` _boolean default=true_
- `sheetName` _string_: if specified, only formulas in that sheet will be flagged for recalculation

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Note

Recalculating formulas can take time so deferring the operation aviods additional processing. However, if you need to recalculate formulas immediately, use [recalculateAllFormulas](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/recalculateAllFormulas).

## Related

[getRecalculateFormulasOnNextOpen](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/getRecalculateFormulasOnNextOpen), [recalculateAllFormulas](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/recalculateAllFormulas), [setReturnCachedFormulaValues](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/setReturnCachedFormulaValues)

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.setCellValue( workbook , "72", 3, 4 ); /* set value of cell */
spreadsheet.setRecalculateFormulasOnNextOpen( workbook , true );
```

## Notes
Spreadsheets generally cache the results of formulas for performance reasons. If you use the library to modify cell values referenced by formulas, the results may therefore not change.

Setting this flag _after_ making changes will ensure that any formulas are recalculated by Excel (or equivalent) the next time the spreadsheet is opened.
