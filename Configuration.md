__%violinPlot__ only requires two arguments: a dataset and a continuous variable:

```
%violinPlot
    (data = sashelp.cars
    ,outcomeVar = mpg_city);
```

Additional arguments allow for grouping and panelling, BY-variable output, chart customization, etc.  All arguments are documented [below](https://github.com/RhoInc/sas-violinPlot/wiki/Configuration#parameters).

# Parameters
Below is a list of required and optional arguments __%violinPlot__ accepts.

## data
_required_

input dataset

## outcomeVar
_required_

continuous outcome variable

## groupVar
_optional_

categorical grouping variable

## panelVar
_optional_

categorical paneling variable

## byVar
_optional_

categorical BY variable

## outPath
_optional_

output directory

## outName
_optional_

output name

## widthMultiplier
_optional_

kernel density width coefficient

## jitterYN
_optional_

display jittered data points?

## quartileYN
_optional_

display color-coded quartiles?

## quartileSymbolsYN
_optional_

display quartiles as symbols?

## meanYN
_optional_

display means?

## trendLineYN
_optional_

display a trend line?

## trendStatistic
_optional_

trend line statistic