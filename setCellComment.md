Sets the comment properties of a cell.
```
setCellComment( workbook, comment, row, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `comment` _struct_
- `row` _numeric_
- `column` _numeric_

The comment struct may contain the following keys:
* `anchor`
* `author`
* `bold`
* `color`
* `comment`
* `fillcolor`
* `font`
* `horizontalalignment`
* `italic`
* `linestyle`
* `linestylecolor`
* `size`
* `strikeout`
* `underline`
* `verticalalignment`
* `visible`

Refer to the [ColdFusion SpreadsheetSetCellComment docs](http://help.adobe.com/en_US/ColdFusion/9.0/CFMLRef/WSc3ff6d0ea77859461172e0811cbec22c24-6733.html) for details

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addColumn( workbook, "a" );
theComment = {
 author="cfsimplicity"
 ,comment="This is the comment in row 1 column 1"
 ,linestyle="dashsys"
 ,color="blue"
};
spreadsheet.setCellComment( workbook, theComment, 1, 1 );
```