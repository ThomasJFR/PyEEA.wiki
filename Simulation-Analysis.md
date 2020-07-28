# Uncertainty Analysis

To analyse the effects of uncertainty in a Project, we can perform a Monte Carlo simulation. This is implemented in the `simulation_analysis` method as shown:

``` Python
from PyEEA import simulation_analysis
my_project.add_cashflows([
    sp.Present(-1000,  title="Capital Costs"),
    us.Annuity(500, 5, title="Annual Benefits")
])

npws = simulation_analysis(my_project, {"Capital Costs": 100})  # Returns a list of simulated NPWs
plt.hist([npw.amount for npw in npws])
plt.show()
```

In the above snippet, the dictionary provides a standard deviation of $100 to the *Capital Costs* cashflow specified in `my_project`'s definition. It then simulates 250 scenarios based on this standard deviation.

By default, the simulation_analysis function returns the net present worth as the valuation, but other valuation methods can be passed using the `valuator` parameter. For example, we could perform a sensitivity analysis for IRR instead:

``` Python
irrs = simulation_analysis (my_project, {"Capital Costs": 100} valuator=my_project.irr)
plt.hist(irrs)
plt.show
```

If a distribution other than a normal distribution is desired, a custom distribution function can be defined. For example, for a triangular distribution:

``` Python
from numpy.random import random
def triangular():
    return random() * 25
npws = simulation_analysis(my_project, {"Capital Costs": triangular}) 
```

By default, 250 simulation iterations are carried out, but this can be manually changed using the `iterations` keyword argument:

``` Python
npws = simulation_analysis(my_project, {"Capital Costs": 100}, iterations=1000)
```
