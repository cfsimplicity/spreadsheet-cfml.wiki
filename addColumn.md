Adds a column or column data to a spreadsheet object.
```
addColumn( workbook, data [, startRow [, startColumn [, insert [, delimiter [, autosize ] ] ] ] ] )
```

## Required arguments

- `workbook` _spreadsheet object_
- `data` _string_ OR _array_: Either a delimited list of cell values or an array of values. The default list delimiter is a comma, but you can specify a different delimiter.

## Optional arguments

- `startRow` _numeric_: the number of the row at which to start adding the column data. If `insert=true` all cells above the start row will be empty. If you omit this argument the column is inserted at the first row after the current last column.
- `startColumn` _numeric_: the number of the column in which to add the data.
- `insert` _boolean default=true_: whether to insert the new data or replace existing values.
- `delimiter` _string default=","_: the character separating column values in your `data` if passed as a list. If your values contain commas, use an alternative delimiter not contained in your data, e.g. |, or preferably pass the data as an array.
- `autosize` _boolean default=false_: whether to adjust the column width automatically to fit the data added.

## Examples
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addColumn( workbook,"a,b" );
// If your data contains commas, use a different delimiter
spreadsheet.addColumn( workbook=workbook,data="Champion, the wonder horse|Bagpuss",delimiter="|" );
```