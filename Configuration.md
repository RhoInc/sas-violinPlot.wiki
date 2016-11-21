__%violinPlot__ only requires two arguments: a dataset and a continuous variable:

```
%violinPlot
    (data = sashelp.cars
    ,outcomeVar = mpg_city);
```

Additional arguments allow for grouping and panelling, BY-variable output, chart customization, etc.  All arguments are documented [below](https://github.com/RhoInc/sas-violinPlot/wiki/Configuration#Parameters).

## Parameters
Below is a list of required and optional arguments __%violinPlot__ accepts.

### data
* [REQUIRED]
input dataset

### outcomeVar
* [REQUIRED]
continuous outcome variable

### groupVar
* [optional]
categorical grouping variable

### panelVar
* [optional]
categorical paneling variable

### byVar
* [optional]
categorical BY variable

### outPath
* [optional]
output directory

### outName
* [optional]
output name

### widthMultiplier
* [optional]
kernel density width coefficient

### jitterYN
* [optional]
display jittered data points?

### quartileYN
* [optional]
display color-coded quartiles?

### quartileSymbolsYN
* [optional]
display quartiles as symbols?

### meanYN
* [optional]
display means?

### trendLineYN
* [optional]
display a trend line?

### trendStatistic
* [optional]
trend line statistic