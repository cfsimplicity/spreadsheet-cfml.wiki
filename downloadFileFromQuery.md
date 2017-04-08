Provides a quick way of downloading a spreadsheet to the browser by passing in a query and a filename. The query column names are included by default as a bold header row.
```
downloadFileFromQuery( data, filename[, addHeaderRow [, boldHeaderRow [, xmlFormat [, contentType ] ] ] ] )
```
## Required arguments
- `data` _query_: the data you want to download
- `filename` _string_: name of the file to download, without the file extension

## Optional arguments
- `addHeaderRow` _boolean default=true_: whether to include the query column names as a header row
- `boldHeaderRow` _boolean default=true_: whether to make the header row bold
- `xmlformat` _boolean default=false_: whether to create an XML spreadsheet (.xlsx)
- `contentType` _string default="application/msexcel" OR "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"_: specify if you wish, otherwise an appropriate MIME type for the spreadsheet will be used

## Example
```
spreadsheet = New spreadsheet();
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
filename = "report";
spreadsheet.downloadFileFromQuery( data,filename );
```