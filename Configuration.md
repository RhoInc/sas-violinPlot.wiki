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
__REQUIRED__

input dataset

## outcomeVar
__REQUIRED__

continuous outcome variable

## groupVar
__optional__

categorical grouping variable

## panelVar
__optional__

categorical paneling variable

## byVar
__optional__

categorical BY variable

## outPath
__optional__

output directory

## outName
__optional__

output name

## widthMultiplier
__optional__

kernel density width coefficient

## jitterYN
__optional__

display jittered data points?

## quartileYN
__optional__

display color-coded quartiles?

## quartileSymbolsYN
__optional__

display quartiles as symbols?

## meanYN
__optional__

display means?

## trendLineYN
__optional__

display a trend line?

## trendStatistic
__optional__

trend line statistic