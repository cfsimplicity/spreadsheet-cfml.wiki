Removes a previously set page break
```
removeRowBreak( workbook, row )
```
## Required arguments

- `workbook` _spreadsheet object_
- `row` _numeric_: row from which to remove the page break

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Examples
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.newXlsx();
rowData = [ "column1", "column2", "column3", "column4" ];
spreadsheet
  .addRows( workbook, [ rowData, rowData, rowData, rowData ] );//add a 4x4 dataset
  .setRowBreak( workbook, 3 );// add a page break after row 3
  .removeRowBreak( workbook, 3 ); // undo the previous action
```