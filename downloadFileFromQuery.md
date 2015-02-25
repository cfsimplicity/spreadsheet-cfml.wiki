Provides a quick way of downloading a spreadsheet to the browser by passing in a query and a filename.
```
downloadFileFromQuery( query, filename[, addHeaderRow, boldHeaderRow, xmlFormat, contentType ] )
```
##Required arguments
- `data` _query_: the data you want to download
- `filename` _string_: name of the file to download, without the file extension

##Optional arguments
- `addHeaderRow` _boolean default=true_: whether to include the query column names as a header row
- `boldHeaderRow` _boolean default=true_: whether to make the header row bold
- `xmlformat` _boolean default=false_: whether to create an XML spreadsheet (.xlsx)
- `contentType` _string_: specify if you wish, otherwise an appropriate MIME type for the spreadsheet will be used

##Notes
The query column names are included by default as a bold header row.