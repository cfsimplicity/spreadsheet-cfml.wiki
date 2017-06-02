Adds dropdown autofilters to the specified range of cells.
```
addAutofilter( workbook, cellRange )
```
## Required arguments
- `workbook` _spreadsheet object_
- `cellRange` _string_: the cell range reference where the filters should appear in the form "A1:Z1"

## Notes
- Autofilters are UI controls allowing the user to only show rows where the column contains the chosen value.
- You set them on columns in one row only, normally the first.
- Ranges containing multiple rows will ignore all but the first specfied row.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.addAutofilter( workbook, "A1:B1" );
```