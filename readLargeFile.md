Uses memory-efficient streaming to read a large XLSX spreadsheet file into one of the following:

* a CFML query object;
* a HTML string;
* a CSV string.

_To process a large XLSX file without reading it into a variable, see [processLargeFile()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/processLargeFile)_
```
readLargeFile( src [, format [, sheetName [, headerRow [, includeHeaderRow [, includeBlankRows [, includeHiddenColumns [, includeHiddenRows [, queryColumnNames  [, queryColumnTypes, [ `makeColumnNamesSafe [, password [, csvDelimiter [, streamingReaderOptions, [ returnVisibleValues ] ] ] ] ] ] ] ] ] ] ] ] ] ] )
```
or
```
readLargeFile( src [, format [, sheetNumber [, headerRow [, includeHeaderRow [, includeBlankRows [, includeHiddenColumns [, includeHiddenRows [, queryColumnNames  [, queryColumnTypes, [ `makeColumnNamesSafe [, password [, csvDelimiter [, streamingReaderOptions, [ returnVisibleValues ] ] ] ] ] ] ] ] ] ] ] ] ] ] )
```

## Required arguments
- `src` _string_: full path to the XLSX file to read

## Optional arguments
- `format` _string default="query"_: "query", "html" or "csv". 
  - "html" returns the sheet data as a string containing a set of HTML table rows/columns, including the `<thead>`/`<tbody>` tags, but excluding the `<table>` start/end tags.
  - "csv" returns the sheet data as a CSV string with values delimited by commas and qualified by double-quotes. Rows are separated by new lines (CRLF).
- `sheetName` _string_: name of the sheet to read
 OR
- `sheetNumber` _numeric default=1_: number of the sheet to read (1 based, not zero-based)
- `headerRow` _numeric_: specify which row is the header to be used for the query column names
- `includeHeaderRow` _boolean default=false_: whether to include the header row from the spreadsheet. 
- `includeBlankRows` _boolean default=false_: whether to include blank rows from the spreadsheet in the query data set. By default blank rows are suppressed.
- `includeHiddenColumns` _boolean default=true_: if set to false, columns formatted as "hidden" will not be included when reading into a query
- `includeHiddenRows` _boolean default=true_: if set to false, rows formatted as "hidden" will not be included when reading into a query
- `queryColumnNames` _string OR array_: a comma-delimited list or an array of the names to use for the query columns in the order the columns appear in the spreadsheet. Note that specifying `queryColumnNames` overrides the use of a `headerRow` for column names.
- `queryColumnTypes` _string_ or _struct_: when reading a spreadsheet into a query, this allows you to specify the column types.
- `makeColumnNamesSafe ` _boolean default=false_: ensure that the CSV column names are safe for use in the resulting query (duplicate free and valid CFML variable names).
- `password` _string_: if supplied the file will be treated as encrypted and the password used to try and open it.
- `csvDelimiter` _string default=","_: delimiter to use if reading the file into a CSV string.
- `streamingReaderOptions` _struct_: the keys `bufferSize` (number of bytes to use) and `rowCacheSize` (number of rows to process at a time) can be used to tune how the streaming reader wrapper processes the file. The defaults are **1024** bytes and **10** rows.
- `returnVisibleValues` _boolean default=false_: return values as they are visible/formatted in each cell rather than the "raw" values. This mostly affects numbers and dates, where you might for example wish to avoid scientific notation.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

See [Read()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/read) for more details and examples.

## Notes

* Only XLSX (XML format) spreadsheet files can be read using this method. It cannot read binary XLS files.
* This method cannot return a workbook object because many standard workbook features are not supported by the streaming reader.
* Not all of the options of [Read()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/read) are available. In particular you cannot specify the rows/columns to read. It will read the entire sheet.
* [More information about the Streaming Reader](https://github.com/pjfanning/excel-streaming-reader) by pjfanning


## Examples
### Read a large spreadsheet file into a query
```
spreadsheet = New spreadsheet();
filepath = ExpandPath( "large.xlsx" );
myQuery = spreadsheet.readLargeFile( src=filepath );
```
### Tune the streaming reader options
```
spreadsheet = New spreadsheet();
filepath = ExpandPath( "large.xlsx" );
streamingOptions = { bufferSize: 2048, rowCacheSize: 20 };
myQuery = spreadsheet.readLargeFile( src=filepath, streamingReaderOptions=streamingOptions  );
```
