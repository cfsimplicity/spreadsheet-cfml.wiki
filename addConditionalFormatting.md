Adds a [conditionalFormatting rule object](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/newConditionalFormatting) to a workbook.
```
addConditionalFormatting( workbook, conditionalFormatting )
```

## Required arguments
- `workbook` _spreadsheet object_
- `conditionalFormatting` _ConditionalFormatting object_: built with [newConditionalFormatting()](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/newConditionalFormatting)

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.


## Examples
```
formatting = spreadsheet.newConditionalFormatting()
  .onCells( "A1:B1" )
  .whenCellValueIs( "GT", 100 )
  .setFormat( { fontColor: "GREEN" } );
wb = spreadsheet.newXlsx();
spreadsheet.addConditionalFormatting( wb, formatting );
```
```
formatting = spreadsheet.newConditionalFormatting()
  .onCells( "A1:B1" )
  .when( "$A1<0" )
  .setFormat( { fontColor: "RED" } );
spreadsheet.newChainable( "xlsx" )
  .addConditionalFormatting( formatting )
  //more chained calls...
;
```