# Cashflows

A cashflow represents a payment (or series of payments) at a discrete point (or points) in time.

## Cashflow Models

### Single Payments

A single payment represents some cash transactions at a period n. Assuming the interest on the cash is positive, payments made closer to the present have more value than those made further into the future.

The *SinglePaymentFactory* contains Present and Future cashflow classes, as shown.

``` Python
from PyEEA import SinglePaymentFactory as sp

sp.Present(1000)                       #  $1000(P)
sp.Future(-1000, 3)                    # -$1000(F, 3)
```

### Uniform Series

It is often desirable to represent a series of recurring cashflows using some kind of mathematical model involving many single payments. Common cashflow models are defined in the *UniformSeriesFactory*, as shown.

``` Python
from PyEEA import UniformSeriesFactory as us

us.Annuity(1000, 5)                     #  $1000('A', [0, 5])
us.Gradient(1000, [4],     100)         #  $1000('G', [0, 4], 100)
us.Geometric(1000, [1, 10], 0.04)       #  $1000('g', [1, 10], 4%)

us.Perpetuity(100)			#  $100('A', 'inf')
us.GeoPerpetuity(100, 0.05)		#  $100('g', 'inf', 5%)
```

### NullCashflow

A `NullCashflow` represents a payment of $0. Any binary operations made with a NullCashflow return the other operand. It is not typically used by a programmer but may appear under certain circumstances as discussed in the following sections.

## Cashflow Operations

### Cashflow Conversion

All cashflows can be converted to three forms:
* Present Value, using `my_cashflow.to_pv(i)`
* Future Value,  using `my_cashflow.to_fv(i, n)`
* Annuity Value, using `my_cashflow.to_av(i, d)`

### Periodic Effect

The cashflow incurred by a model at a period *n* can be retrieved as follows:

``` Python
my_annuity = us.Annuity(1000, 10)

my_annuity.cashflow_at(5)  # Output: $1000(F, 5)
# Or, Equivalently,
my_annuity @ 5             # Output: $1000(F, 5)
```

If the model incurs no cashflow at the specified period *n*, a `NullCashflow` is returned instead.

### Cashflow Arithmetic

Under some circumstances, cashflows can be summed. Typically, the cashflows being operated on must be commensurate. A general ruleset is as follows:

* Present payments can be summed
* Future payments with the same *n* can be summed
* Annuities with the same *d* can be summed (*NOT IMPLEMENTED*)