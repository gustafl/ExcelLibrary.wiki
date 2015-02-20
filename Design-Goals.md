This page lists the main design ideas that went into making ExcelLibrary.

## Intuitive and well-documented

The API should be as simple and intuitive as possible, and everything about it should be well-documented.

## Limited but extendable

The aim of the project is to simplify reading from and writing to Excel workbooks (.xlsx). The library can distinguish values of different data types (using the `Cell.Type` property), but does not support any formatting properties. Creating new workbooks is not supported per se, but achievable just as well by including a template workbook in your project. Thanks to the use of `IEnumerable<T>` collections in the library, you can query most objects using LINQ.

## No Dependencies

The library is not built on any existing Excel API, such as _Open XML SDK_, _OLE DB_, or _Primary Interop Assembly (PIA)_. The first is unwieldy, confusing and requires a large dependency. The other two are outdated. The dependencies of ExcelLibrary are limited to the _.NET Framework_ (4.5 and above). This design choice makes ExcelLibrary very small (less than 25 kb) and easy to include in other solutions.