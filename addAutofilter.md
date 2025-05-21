Adds dropdown autofilters to the specified range of cells.
```
addAutofilter( workbook[, cellRange, row ] )
```

## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `cellRange` _string_: the cell range reference where the filters should appear in the form "A1:Z1"
- `row` _numeric default=1_: if `cellRange` is missing or empty, apply the autofilters to this entire row

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Notes
- Autofilters are UI controls allowing the user to only show rows where the column contains the chosen value.
- You set them on columns in one row only, normally the first.
- If you don't specify a cell range or row, the autofilters will be applied to all columns in the first row.
- The `cellRange` argument overrides any `row` specified.
- Ranges containing multiple rows will ignore all but the first specified row.

## Examples
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] )
spreadsheet = New spreadsheet-cfml.Spreadsheet()
workbook = spreadsheet.workbookFromQuery( data )
spreadsheet.addAutofilter( workbook ) //apply to all columns in the first row
workbook2 = spreadsheet.workbookFromQuery( data )
spreadsheet.addAutofilter( workbook2, "A1" ) //apply just to the first column
```