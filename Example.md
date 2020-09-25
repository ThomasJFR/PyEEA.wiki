# Example

``` Python
from PyEEA import Project  # Project Object
from PyEEA import Present, Annuity  # Cashflow Models
from PyEEA import DecliningBalance  # Depreciation Model

sample = Project("", interest=0.12)
sample.add_tax("VAT", 0.25)
sample.add_cashflows([
    DecliningBalance([
        Present(-10000, title="Purchase Cost"),
        Present(-2000,  title="Installation Cost"),
    ], rate=0.25, d=10, title="VAT Shield"),
    Annuity(100, 10, "Revenues"),
])
print("Project NPW:", sample.npw())
sample.show()
```