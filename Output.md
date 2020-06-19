# Output

There are several ways to visualize cashflows and projects, some of which are implemented in this library.

## Spreadsheet

A project can be exported as an Excel spreadsheet as follows:

``` Python
from PyEEA.output import write_excel

write_excel("myfile.xlsx", my_project)
```

Additional feature columns can be added to the spreadsheet using the `features` argument:

``` Python
from PyEEA.output import SpreadsheetFeature as ssf
write_excel("myfile.xlsx", my_project, features=[
    ssf.NPW,  # Net Present Worth per Period
    ssf.CNPW  # Cumulative Net Present Worth
])
```