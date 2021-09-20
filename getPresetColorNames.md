Returns the predefined colour names available when using [Formatting options](https://github.com/cfsimplicity/lucee-spreadsheet/wiki/Formatting-options)
```
getPresetColorNames()
```
## Return value
array (of strings)

## Required arguments
None

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Example
```
spreadsheet = New spreadsheet();
availableNames = spreadsheet.getPresetColorNames();
```