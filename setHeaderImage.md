Adds an image to a spreadsheet print header.
```
setHeaderImage( workbook=workbook, position, image ); // file path
setHeaderImage( workbook=workbook, position, image, imageType ); // object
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
spreadsheet.addRow( workbook, [ "a", "b", "c", "d", "e" ] );
imagePath = ExpandPath( "blue.jpg" );
spreadsheet.setHeaderImage( workbook, "centre", imagePath );
spreadsheet.setSheetTopMargin( workbook, 2 );
spreadsheet.write( workbook, ExpandPath( "text.xlsx" ), true );
```
![Excel print preview showing header image](https://user-images.githubusercontent.com/456718/115019267-ddf22a00-9eb0-11eb-9eb5-2902f682ee31.png)

## Example 2: Using an image object
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.newXlsx();
spreadsheet.addRow( workbook, [ "a", "b", "c", "d", "e" ] );
imageObject = ImageRead( "https://docs.lucee.org/assets/images/lucee-logo-bw.png" );
spreadsheet.setHeaderImage( workbook, "left", imageObject , "png" );
spreadsheet.setSheetTopMargin( workbook, 3 );
spreadsheet.write( workbook, ExpandPath( "text.xlsx" ), true );
```
![Excel print preview showing header image](https://user-images.githubusercontent.com/456718/115019780-8ef8c480-9eb1-11eb-8c57-ba9dd606626c.png)