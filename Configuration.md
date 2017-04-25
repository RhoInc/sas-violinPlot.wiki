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

## Required arguments

### `data`
input dataset

### `outcomeVar`
continuous outcome variable

## Grouping, paneling, and BY-group arguments

### `groupVar`
_optional_

categorical grouping variable

### `panelVar`
_optional_

categorical paneling variable

### `byVar`
_optional_

categorical BY variable

## Output arguments

### `outPath`
_optional_

output directory

**default:** `.` (working directory)

### `outName`
_optional_

output name

**default:** `violinPlot`

## Plotting arguments

### `widthMultiplier`
_optional_

kernel density width coefficient

**default:** `1`

### `jitterYN`
_optional_

display jittered data points?

**default:** `Yes`

### `quartileYN`
_optional_

display color-coded quartiles?

**default:** `Yes`

### `quartileSymbolsYN`
_optional_

display quartiles as symbols?

**default:** `No`

### `meanYN`
_optional_

display means?

**default:** `Yes`

### `trendLineYN`
_optional_

display a trend line?

**default:** `Yes`

### `trendStatistic`
_optional_

statistic which trend line connects

**default:** `Median`
