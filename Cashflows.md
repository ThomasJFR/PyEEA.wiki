# Cashflows

A cashflow represents a payment or series of payments at some point in time.

## Cashflow Models

Cashflows share two common features:
 * Titles: All cashflows have some human-readable name
 * Tags: Cashflows may have string tags that identify them as belonging to a particular group; see [[Taxation]]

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

### Forecast Models

Forecast models apply a more complex behaviour to cashflows as they progress in time.

``` Python
from PyEEA import LearningCurve,

LearningCurve(-10000, 0.)
```


### Dynamic Series

A dynamic series represents a cashflow whose behaviour cannot be concisely described by mathematics. (An example might include taxes that apply to a set of cashflows) Instead of an _amount_, these cashflows have an _amount_fun_ function which can be called to generate a cashflow at period n.

``` Python
from PyEEA import DynamicSeriesFactory as ds

ds.TaxCashflow(...)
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

It can be desirable to get a particular cashflow at a point in time when considering more complex cashflow models. The cashflow incurred by a model at a period *n* can be retrieved as follows:

``` Python
my_cashflow.cashflow_at(5)  # Output: $1000(F, 5)
# Or, Equivalently,
my_cashflow[5]              # Output: $1000(F, 5)

my_cashflow[6,8]  # Gets the cashflows incurred at periods 6 and 8
my_cashflow[:3]   # Gets the cashflows incurred up to and including period 3
my_cashflow[2:5]  # Gets the cashflows incurred between periods 2 and 5, inclusive
my_cashflow[::2]  # Gets the cashflows incurred from every second period
```

If the model incurs no cashflow at the specified period *n*, a `NullCashflow` is returned instead.

### Cashflow Arithmetic

Under some circumstances, cashflows can be summed. Typically, the cashflows being operated on must be commensurate. A general ruleset is as follows:

* Present payments can be summed
* Future payments with the same *n* can be summed
* Annuities with the same *d* can be summed (*NOT IMPLEMENTED*)