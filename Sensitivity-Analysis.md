# Sensitivity Analysis

To determine which cashflows most significantly affect the valuation of a project, we can perform a sensitivity analysis. A sensitivity analysis iteratively multiplies the characteristic amount of each Cashflow by a set of factors. The analysis returns a dictionary of cashflow titles as keys and lists of valuations given a set of input factors. An example is shown below.

``` Python
from PyEEA import sensitivity_analysis
my_project.add_cashflows([
    sp.Present(-1000,  title="Capital Costs"),
    us.Annuity(500, 5, title="Annual Benefits")
])
factors = [0.7, 0.85, 1, 1.15, 1.30]

npw_sensitivities = sensitivity_analysis(my_project, factors)
# Returns a dict, as shown:
# {
#    "Capital Costs": [$1,102.39(P), $952.39(P), $802.39(P), $652.39(P), $502.39(P)],
#    "Annual Benefits": [$261.67(P), $532.03(P), $802.39(P), $1,072.75(P), $1,343.10(P)]
# }

```
By default, the sensitivity_analysis function returns the net present worth as the valuation, but other valuation methods can be passed using the `valuator` parameter. For example, we could perform a sensitivity analysis for IRR instead:

``` Python
irr_sensitivities = sensitivity_analysis(my_project, factors, valuator=my_project.irr)
# Returns a dict, as shown:
# {
#    "Capital Costs": [0.657125  0.514381  0.410415  0.330506  0.266656],
#    "Annual Benefits": [0.221063  0.318237  0.410415  0.499036  0.585028]
# }
```