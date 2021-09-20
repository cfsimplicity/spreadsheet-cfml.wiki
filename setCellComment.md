Sets the comment properties of a cell.
```
setCellComment( workbook, comment, row, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `comment` _struct_
- `row` _numeric_
- `column` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

The comment struct may contain the following keys:
* `anchor`
* `author`
* `bold`
* `color`
* `comment`
* `font`
* `italic`
* `size`
* `strikeout`
* `underline`
* `visible`

The following keys are currently only supported with XLS (binary) workbooks - they will have no effect on XLSX workbooks:

* `fillcolor`
* `horizontalalignment`
* `linestyle`
* `linestylecolor`
* `verticalalignment`

Refer to the [ColdFusion SpreadsheetSetCellComment docs](https://helpx.adobe.com/coldfusion/cfml-reference/coldfusion-functions/functions-s/spreadsheetsetcellcomment.html) for details

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addColumn( workbook, "a" );
theComment = {
 author="cfsimplicity"
 ,comment="This is the comment in row 1 column 1"
 ,bold="true"
 ,color="blue"
};
spreadsheet.setCellComment( workbook, theComment, 1, 1 );
```