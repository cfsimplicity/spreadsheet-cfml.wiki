Deletes the **data**  in multiple columns (without deleting the columns).
```
deleteColumns( workbook, range )
```
## Required arguments
- `workbook` _spreadsheet object_
- `range` _string_: a comma-delimited list of ranges.Each value can be either a single number or a range of numbers with a hyphen, e.g. "1,2-5"

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.deleteColumns( workbook,"1-2" );
```