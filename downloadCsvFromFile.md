Provides a quick way of downloading a CSV file generated from an Excel spreadsheet file.
```
downloadCsvFromFile( src, filename[, columns [, columnNames [, headerRow [, rows [, sheetName [, includeHeaderRow [, includeBlankRows [, fillMergedCellsWithVisibleValue [, includeHiddenColumns [, delimiter ] ] ] ] ] ] ] ] ] ] )
```
or
```
downloadCsvFromFile( src, filename, [columns [, columnNames [, headerRow [, rows [, sheetNumber [, includeHeaderRow [, includeBlankRows [, fillMergedCellsWithVisibleValue [, includeHiddenColumns [, delimiter ] ] ] ] ] ] ] ] ] ] )
```
## Required arguments
- `src` _string_: full path to the file to read
- `filename` _string_: name of the file to download, without the file extension

## Optional arguments
- `columns` _string_: specify the columns you want to read as a comma-delimited list of ranges. Each value can be either a single number or a range of numbers with a hyphen, e.g. "1,2-5"
- `columnNames` _string_: a comma-delimited list of the names to use for the query columns in the order the columns appear in the spreadsheet. If you specify fewer names than the total number of columns, the remaining column names will be in the form _columnX_. Note that specifying `columnNames` overrides use of a `headerRow` for column names.
- `headerRow` _numeric_: specify which row is the header to be used for the query column names
- `rows` _string_: specify the rows you want to read as a comma-delimited list of ranges. Each value can be either a single number or a range of numbers with a hyphen, e.g. "1,2-5"
- `sheetName` _string_: name of the sheet to read
 OR
- `sheetNumber` _numeric default=1_: number of the sheet to read (1 based, not zero-based)
- `includeHeaderRow` _boolean default=false_: whether to include the header row from the spreadsheet (NB: the default is the opposite to Adobe ColdFusion 9, which is `excludeHeaderRow=false`). 
- `includeBlankRows` _boolean default=false_: whether to include blank rows from the spreadsheet in the query data set. By default blank rows are suppressed.
- `fillMergedCellsWithVisibleValue` _boolean default=false_: if the source sheet contains merged cells, set the value of each cell in the merged region to the visible value stored in the top/left-most cell
- `includeHiddenColumns` _boolean default=true_: if set to false, columns formatted as "hidden" will not be included when reading into a query
- `delimiter` _string default=","_: delimiter to use.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Example
```
spreadsheet = New spreadsheet();
filepath = ExpandPath( "report.xls" );
spreadsheet.downloadCsvFromFile( filepath,filename );
```