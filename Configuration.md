# Overview
`%violinPlot` only requires two arguments: a dataset and a continuous variable:

```
%violinPlot
    (data = sashelp.cars
    ,outcomeVar = mpg_city);
```

Additional arguments allow for grouping and paneling, BY-group output, chart customization, etc.  All arguments are documented [below](https://github.com/RhoInc/sas-violinPlot/wiki/Configuration#parameters).

# Parameters
Below is a list of required and optional arguments `%violinPlot` accepts.

### `data`
__required__

input dataset

### `outcomeVar`
__required__

continuous outcome variable

## Grouping, paneling, and BY-group arguments

### `groupVar`

categorical grouping variable

### `panelVar`

categorical paneling variable

### `byVar`

categorical BY variable

## Output arguments

### `outPath`

output directory

**default:** _._ (working directory)

### `outName`

output name

**default:** _violinPlot_

## Plotting arguments

### `widthMultiplier`

kernel density width coefficient

**default:** _1_

### `jitterYN`

display jittered data points?

**default:** _Yes_

### `quartileYN`

display color-coded quartiles?

**default:** _Yes_

### `quartileSymbolsYN`

display quartiles as symbols?

**default:** _No_

### `meanYN`

display means?

**default:** _Yes_

### `trendLineYN`

display a trend line?

**default:** _Yes_

### `trendStatistic`

statistic which trend line connects

**default:** _Median_
