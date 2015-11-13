Adds multiple rows from a query to a spreadsheet.
```
addRows( workbook, data[, row, column, insert, autoSizeColumns, includeQueryColumnNames ] )
```
##Required arguments
- `workbook` _spreadsheet object_
- `data` _query_

##Optional arguments
- `row` _numeric_: Row number at which to insert or replace the data. When inserting, existing rows below will be shifted down. If you omit this value, the rows are inserted after the last row in the sheet.
- `column` _numeric_: The column at which to add the row data. Columns to the left of this column will be empty.
- `insert` _boolean default=true_: whether to insert the new data or replace existing values.
- `autoSizeColumns` _boolean default=false_: whether to adjust the column widths automatically to fit the data added.
- `includeQueryColumnNames` _boolean default=false_: whether to include the query column names as the first of the rows being added.

##Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addRows( workbook,data );
```