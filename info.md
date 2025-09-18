Returns properties of a spreadsheet as a struct.
```
info( workbookOrPath[, password] )
```
## Required arguments
- a workbook object or the full path to a spreadsheet file

## Optional arguments
- `password` _string_: if supplied and the first argument is a file path, the file will be treated as encrypted and the password used to try and open it.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes but ends the chain.

## Properties returned
* Author
* Category
* Comments
* CreationDate
* LastEdited
* LastAuthor
* LastSaved
* Keywords
* Manager
* Company
* Subject
* Title
* Sheets (number of sheets)
* SheetNames (list of sheet names)
* SpreadsheetType (Excel or Excel 2007)

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
infoToAdd = {
 author="Bob"
 ,category="Testing"
 ,lastAuthor="Anne"
 ,comments="OK"
 ,keywords="test"
 ,manager="Diane"
 ,company="Acme Ltd"
 ,subject="tests"
 ,title="Test figures"
};
spreadsheet.addInfo( workbook,infoToAdd );
info = spreadsheet.info( workbook );
```