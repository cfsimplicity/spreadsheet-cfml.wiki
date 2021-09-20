Adds an image to a spreadsheet print footer.
```
setFooterImage( workbook=workbook, position, image ); // file path
setFooterImage( workbook=workbook, position, image, imageType ); // object
```
## Required arguments
- `workbook` _spreadsheet object_
- `position` _string_ where to place the image in the header. Possible values: `left` or `l`, `center` or `centre` or `c`, `right` or `r`
- `image` EITHER _string_: absolute path to the image file, OR _image object_: a CFML image object
- `imageType` (only required if `image` is a CFML image object): _string_: Possible values: `dib`, `emf`, `jpeg`, `jpg`, `pict`, `png`, `wmf`

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Notes
1. _You can only add header and footer images to XLSX files_ (i.e. Microsoft's XML format).
2. You cannot add header/footer images to an _existing spreadsheet which already has one or more header/footer images_.
3. Images may only appear when using Microsoft Excel. They are not supported in LibreOffice or Google Sheets.

## Example 1: Using an image file
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.newXlsx();
path = "c:/temp/picture.png";
spreadsheet.setFooterImage( workbook, "centre", path );
```
## Example 2: Using an image object
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.newXlsx();
imageObject = ImageNew( "", 10, 10, "rgb", "blue" );
spreadsheet.setFooterImage( workbook, "left", imageObject, "png" );
```