Reads a spreadsheet file into one of the following:

* a spreadsheet object;
* a CFML query object;
* a HTML string;
* a CSV string.
```
read( src [, format [, columns [, columnNames [, headerRow [, rows [, sheetName [, includeHeaderRow [, includeBlankRows [, fillMergedCellsWithVisibleValue [, includeHiddenColumns [, includeRichTextFormatting [, password [, csvDelimiter ] ] ] ] ] ] ] ] ] ] ] ] ] )
```
or
```
read( src [, format [, columns [, columnNames [, headerRow [, rows [, sheetNumber [, includeHeaderRow [, includeBlankRows [, fillMergedCellsWithVisibleValue [, includeHiddenColumns [, includeRichTextFormatting [, password [, csvDelimiter ] ] ] ] ] ] ] ] ] ] ] ] ] )
```

## Required arguments
- `src` _string_: full path to the file to read

## Optional arguments
- `format` _string_: "query", "html" or "csv". If omitted, returns a spreadsheet object.
  - "html" returns the sheet data as a string containing a set of HTML table rows/columns, including the `<thead>`/`<tbody>` tags, but excluding the `<table>` start/end tags.
  - "csv" returns the sheet data as a CSV string with values delimited by commas and qualified by double-quotes. Rows are separated by new lines (CRLF).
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
- `includeRichTextFormatting` _boolean default=false_: if set to true, basic font formatting of text within cells will be converted to HTML using `<span>` tags with inline CSS styles. Only the following formats are supported:
  - bold
  - color
  - italic
  - strikethrough
  - underline
- `password` _string_: if supplied the file will be treated as encrypted and the password used to try and open it.
- `csvDelimiter` _string default=","_: delimiter to use if reading the file into a CSV string.

## Examples
### Read a spreadsheet file into a query
```
spreadsheet = New spreadsheet();
filepath = ExpandPath( "report.xls" );
myQuery = spreadsheet.read( src=filepath,format="query" );
```
### Read a spreadsheet file into a spreadsheet object
```
spreadsheet = New spreadsheet();
filepath = ExpandPath( "report.xls" );
mySpreadSheetObject = spreadsheet.read( filepath );
```