This page lists the main design goals that went into ExcelLibrary.

## Intuitive and well-documented

The API should be as simple and intuitive as possible, and everything about it should be well-documented.

## Limtited but extendable

The aim is to simplify reading from and writing data to workbooks (creating new workbooks may be implemented later). All other Excel functionality, such as formulas, layout, and diagrams are out of scope with this library. The properties and methods available should be limted to what you typically need, rather than overloading the API with every possible variant. Most classes return IEnumerable collections to make it easy to find what you need using LINQ, when the built-in properties and methods are not enough.

## No Dependencies

The library should not be built on any existing Excel API, such as _Open XML SDK_, _OLE DB_, or _Primary Interop Assembly (PIA)_. The first is unwieldy, confusing and requires a large dependency. The other two are outdated. The dependencies of ExcelLibrary should be limited to the .NET Framework (4.5 and above). This design choice makes ExcelLibrary very small (less than 25 kb) and easy to include in other solutions.

## Office Open XML (.xlsx) support only

Support `.xlsx` files only. Ignore the old `.xls` format.