This page lists the unit tests included in `ExcelLibrary.Tests`.

## Workbook and WorkbookOptions

* Open a file.
* Open a file with `IncludeHidden` set to `true`.
* Get `Workbook.File`.
* Get `Workbook.Options.IncludeHidden`.
* Get sheets excluding hidden.
* Get sheets including hidden.
* Get shared strings.

## Sheet

* Get `Sheet.Name`.
* Get `Sheet.Id`.
* Get `Sheet.Path`.
* Get `Sheet.Hidden`.
* Get `Sheet.Workbook`.
* Open a sheet.
* Get rows excluding hidden.
* Get columns excluding hidden.
* Get rows including hidden.
* Get columns including hidden.
* Get a row by index.
* Get a column by index.
* Get all cells excluding hidden.
* Get all cells including hidden.
* Get a cell by row index and column index.
* Get a cell by name.

The following test is an integrity check:

* Make sure the total number of cells are the same in `Sheet.Rows` and `Sheet.Columns`.

The tests below attempt to provoke exceptions:

* Try get rows before calling `Sheet.Open()`.
* Try get a non-existing row by index.
* Try get a non-existing column by index.
* Try get a hidden row with `IncludeHidden` set to `false`.
* Try get a hidden column with `IncludeHidden` set to `false`.
* Try get all cells on an empty sheet.
* Try get a non-existing cell by row index and column index.
* Try get a non-existing cell by name.
* Try get a cell in a hidden row.
* Try get a cell in a hidden column.

In all cases, the library should return `null` or empty collections rather than throwing exceptions.

## Row

* Get `Row.Index`.
* Get `Row.Hidden`.
* Get `Row.Sheet`.
* Get all cells in row.
* Get a cell in row by index.
* Try get a cell in a hidden column in the row.

## Column

* Get `Column.Index`.
* Get `Column.Hidden`.
* Get `Column.Sheet`.
* Get all cells in column.
* Get a cell in column by index.
* Try get a cell in a hidden row in the column.

## Cell

* Get `Cell.Type` (not implemented).
* Get `Cell.Value`.
* Get `Cell.Row`.
* Get `Cell.Column`.