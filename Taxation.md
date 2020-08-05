# Taxation

Projects can be taxed using the `Tax` constructs. Taxes generate a `Dynamic` cashflow series instance based on other cashflows in a `Project`.

``` Python
from PyEEA import Project
from PyEEA import SinglePaymentFactory as sp
from PyEEA import UniformSeriesFactory as us
from PyEEA import TaxationHelper as th, DepreciationHelper as dh
from PyEEA.output import write_excel, SpreadsheetFeature as ssfs
from matplotlib import pyplot as plt

taxed_project = Project("Lumber Spotter", 0.22)
taxed_project.add_cashflows([
    dh.DecliningBalance(sp.Present(-80000, title="Capital"), 0.25, 10, first_claim=0.50,tags="CCA"),
    us.Annuity( 55000, 10, tags="CCA", title="Gross Income"),
    us.Annuity(-25000, 10, tags="CCA", title="Expenses"),
])

taxed_project.to_cashflowdiagram()
taxed_project.add_tax(th.Tax("CCA", 0.40))

# Yields taxes per period equal to [8000,5000,6750,8063,9047,9785,10339,10754,11066,11299]
```