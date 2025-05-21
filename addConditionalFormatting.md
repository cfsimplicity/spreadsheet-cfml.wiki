Adds a [conditionalFormatting rule object](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/newConditionalFormatting) to a workbook.
```
addConditionalFormatting( workbook, conditionalFormatting )
```

## Required arguments
- `workbook` _spreadsheet object_
- `conditionalFormatting` _ConditionalFormatting object_: built with [newConditionalFormatting()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/newConditionalFormatting)

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Related

[newConditionalFormatting()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/newConditionalFormatting)

## Examples
```
spreadsheet = New spreadsheet-cfml.Spreadsheet()
formatting = spreadsheet.newConditionalFormatting()
  .onCells( "A1:B1" )
  .whenCellValueIs( "GT", 100 )
  .setFormat( { fontColor: "GREEN" } )
workbook = spreadsheet.newXlsx()
spreadsheet.addConditionalFormatting( workbook, formatting )
```
```
formatting = spreadsheet.newConditionalFormatting()
  .onCells( "A1:B1" )
  .when( "$A1<0" )
  .setFormat( { fontColor: "RED" } )
spreadsheet.newChainable( "xlsx" )
  .addConditionalFormatting( formatting )
  //more chained calls...
```