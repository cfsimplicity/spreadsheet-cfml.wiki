Returns properties of the currently active, or specified sheet within a workbook as a struct.
```
sheetInfo( workbook[, sheetNumber ] )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `sheetNumber` _numeric_: specific sheet to return info about (default is the currently active sheet)

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes but ends the chain.

## Properties returned
* displaysAutomaticPageBreaks (boolean)
* displaysFormulas (boolean)
* displaysGridlines (boolean)
* displaysRowAndColumnHeadings (boolean)
* displaysZeros (boolean)
* hasComments (boolean)
* hasMergedRegions (boolean)
* isCurrentActiveSheet (boolean)
* isHidden (boolean)
* isRightToLeft (boolean)
* name (string)
* numberOfMergedRegions (integer)
* position (integer) _from version 4.1.0_
* printOrientation _from version 4.7.0_
* printsFitToPage (boolean)
* printsGridlines (boolean)
* printsHorizontallyCentered (boolean)
* printsRowAndColumnHeadings (boolean)
* printsVerticallyCentered (boolean)
* recalculateFormulasOnNextOpen (boolean)
* visibility (string): one of "VISIBLE", "HIDDEN", "VERY_HIDDEN"

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
firstSheetProperties = spreadsheet.sheetInfo( workbook );
spreadsheet.createSheet( workbook, "second sheet" );
secondSheetProperties = spreadsheet.sheetInfo( workbook, 2 );
```