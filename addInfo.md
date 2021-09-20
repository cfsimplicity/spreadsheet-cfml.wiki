Sets document properties for a new spreadsheet or modifies properties for an existing spreadsheet. 
```
addInfo( workbook, info )
```
## Required arguments
- `workbook` _spreadsheet object_
- `info` _struct_: valid keys are:
 - author
 - category
 - comments
 - company
 - keywords 
 - lastAuthor
 - manager
 - subject
 - title

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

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
```