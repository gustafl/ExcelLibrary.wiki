There's a unit test project in the works. This page describes the tests planned for each class:

## Workbook

* Open a file.
* Open a file with options.
* Count sheets excluding hidden
* Count sheets including hidden
* Get `Workbook.File`.
* Get `Workbook.Options`.
* Get `Workbook.Options` when workbook was opened without options.
* Get shared strings count.

Note: Can you test `LoadWorkbookXml()`, `LoadWorkbookXmlRels()`, and `LoadSharedStrings()` separately? Can you test private methods at all?

## WorkbookOptions

See Workbook.

## Sheet

* Get `Sheet.Name`.
* Get `Sheet.Id`.
* Get `Sheet.Path`.
* Get `Sheet.Name`.
* Open a sheet.
* Get `Sheet.Rows` count.
* Get `Sheet.Rows` count before calling `Sheet.Open()`.
* Get `Sheet.Columns` count.
* Make sure the total number of cells are the same in `Sheet.Rows` and `Sheet.Columns`.
* Get all cells.
* Get all cells on an empty sheet and make sure it returns an empty enumerable if possible, otherwise null.
* Get a Sheet.Cell() by row index and column index.
* Get a non-existing Sheet.Cell() by row index and column index and make sure it returns null.
* Get a Sheet.Cell() by name.
* Get a non-existing Sheet.Cell() by name and make sure it returns null.
* Get a Row by index.
* Get a non-existing Row by index and make sure it returns null.
* Get a Column by index.
* Get a non-existing Column by index and make sure it returns null.
* Get hidden columns.

## Row

* Get Row properties (Index, Hidden, and Sheet).
* Get all cells.
* Get a cell by (column) index.

## Column

* Get Column properties (Index, Hidden, and Sheet).
* Get all cells.
* Get a cell by (row) index.

## Cell

* Get Cell properties (Type, Value)
* Get row index.
* Get column index.