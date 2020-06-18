# Projects

A Project is a collection of [[Cashflows]].

## Project Operations

### Adding Cashflows

The intent of this library is to provide a clear illustration of cashflows within a project. 
The library is designed such that syntax can be written in a line-by-line fashion, similar to a typical spreadsheet.

For example, a simple project may have cashflows that look like this

``` Python
from PyEEA import Project
from PyEEA import SinglePaymentFactory as sp

my_project = Project(interest=0.12)

my_project                               \
    .add_cashflow(sp.Present(-1200))     \
    .add_cashflow( sp.Future( 100,  1))  \
    .add_cashflow( sp.Future( 200,  3))  \
    .add_cashflow( sp.Future( 1200, 5))

print("Net Present Worth of Project: $%.2f" % my_project.npw())
# Output: Net Present Worth of Project: $-287.45
```

An equivalent iterable syntax is also supported when supplying cashflows to a project

``` Python
my_project.add_cashflows([
    sp.Present(-1200),
     sp.Future( 100, 1),
     sp.Future( 300, 3),
     sp.Future( 1200, 5)
])
```

### Accessing Cashflows

The cashflows within a project can be accessed using an indexing-slicing syntax, as shown.

``` Python
my_project[1]    # Gets the cashflows at period 1
my_project[2,5]  # Gets the cashflows at periods 2 and 5
my_project[:3]   # Gets the cashflows up to and including period 3
my_project[2:5]  # Gets the cashflows between periods 2 and 5, inclusive
my_project[::2]  # Gets the cashflows from every second period
```

### Valuation

Once a project has been populated with cashflows, we can valuate the project using a variety of valuation methods:

``` Python
my_project.npw()   # Net Present Worth / Net Present Value
my_project.bcr()   # Benefit-to-Cost Ratio
my_project.eucf()  # Equivalent Uniform Cashflow
my_project.irr()   # Internal Rate of Return
my_project.mirr()  # Modified Internal Rate of Return
```