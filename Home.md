# Overview

A violin plot is a method of plotting numeric data. It is similar to box plot with a rotated kernel density plot on each side ([Wikipedia](https://en.wikipedia.org/wiki/Violin_plot)).

## Example output
Below is a simple plug-and-play example which produces a violin plot of the `MPG_CITY` variable in the `SASHELP.CARS` example dataset.  The output looks like so:

![Example](https://github.com/RhoInc/sas-violinPlot/wiki/img/violinPlot-example.png)

## Plug-and-play example
Run the code below in your local SAS session.

```
/*------------------------------------------------------------------------------------------------\
  Include %violinPlot directly from GitHub.
\------------------------------------------------------------------------------------------------*/

    %let repo = https://github.com/RhoInc/sas-violinPlot;
    %let file = src/violinPlot.sas;
    %let fileURL = %sysfunc(tranwrd(%nrbquote(&repo), github.com, raw.githubusercontent.com))/master/&file;

    filename fileURL url "&fileURL";
        %include fileURL;
    filename fileURL;

/*------------------------------------------------------------------------------------------------\
  Output a violin plot of SASHELP.CARS.MPG_CITY.
\------------------------------------------------------------------------------------------------*/

    %sysexec C:;
    %sysexec 'cd "Users\%USERNAME%"';
    ods pdf
        file = 'Violin Plot of City MPG.pdf';

        %violinPlot
            (data = sashelp.cars
            ,outcomeVar = mpg_city);

    ods pdf close;
```