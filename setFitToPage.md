Turn the currently active sheet's "fit-to-page" print option on or off.

When enabled, the sheet's contents will be scaled onto a single page by default. Use the `pagesWide` and `pagesHigh` arguments to control how many pages to fit the columns/rows into when printed.
```
setFitToPage( workbook, state[, pagesWide[, pagesHigh] ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `state` _boolean_: true/false to enable/disable

## Optional arguments
- `pagesWide` _integer_: number of pages to fit the sheet's columns into: use 0 for no horizontal fit
- `pagesHigh` _integer_: number of pages to fit the sheet's rows into: use 0 for no vertical fit

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
// fit the columns into one page, but allow the rows to fill as many pages as needed when printed
spreadsheet.setFitToPage( workbook, true, 1, 0 );
```