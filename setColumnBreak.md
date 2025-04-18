Inserts a page break for printing after the specifed column.
```
setColumnBreak( workbook, column )
```
## Required arguments

- `workbook` _spreadsheet object_
- `column ` _numeric_: column after which to insert the page break

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Related

[removeColumnBreak](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/removeColumnBreak)

## Examples
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.newXlsx();
rowData = [ "column1", "column2", "column3", "column4" ];
spreadsheet
  .addRows( workbook, [ rowData, rowData, rowData, rowData ] );//add a 4x4 dataset
  .setColumnBreak( workbook, 3 );// add a page break after column 3
```