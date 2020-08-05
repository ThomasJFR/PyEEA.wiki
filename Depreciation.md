# Depreciation

When making large capital purchases, it is often desirable for accountants to spread the purchase out over multiple periods to better reflect the usefulness of the asset. In other words, depreciation converts a large sum of single payments at a single period to a non-uniform series of cashflows.

Us engineers don't much care for the book costs. However, depreciation can generate a tax shield, reducing negative cashflows imposed by [[Taxation]], which is important to consider!

## Depreciation Models

### Straight Line Depreciation

The straightest model of depreciation 

### Sum of Years Digits

### Double Declining Balance

``` Python
from PyEEA import SinglePaymentFactory as sp
from PyEEA import DepreciationHelper as dh

# ...

dh.DoubleDecliningBalance(0.25, 10, title="Truck Purchase", cashlows=[
    sp.Present(-250000, title="Truck Purchase"),
    sp.Present(-10000,   title="Operator Training")
])
```