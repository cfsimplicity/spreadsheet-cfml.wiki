Returns the contents of a spreadsheet object as a byte array.
```
readBinary( workbook )
```
## Required arguments
- `workbook` _spreadsheet object_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes but ends the chain.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
//create a binary variable ready for downloading
binary = spreadsheet.readBinary( workbook );
```