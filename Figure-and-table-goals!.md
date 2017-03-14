## Table of varieties we worked on 
Give: Variety name // number of individuals (n) // how many of those flowered? // mean BB date // mean flowering date // in experiment? (yes/no column)

... as a start we could make this in a csv file or Excel file. Focus only on the ones we would have included in experiment (see list in heattol_vars.xls). 

## We want a figure showing flowering by treatment .... 
But first we need to figure out which data are best to show this. So:

1. percflow (try mean across two stems, with na.rm=TRUE)

2. caps (try mean across two stems, with na.rm=TRUE)

3. bagbuds (try mean across two stems, with na.rm=TRUE)

4. perflowering as measured by vFcount and vFexpec (try mean across two stems, with na.rm=TRUE) ... need to complete code in Flowgraphs that Lizzie started to get these estimates into percents. 

For each of these make a simple dotplot or boxplot (see ggplot) of each by treatment. 

As a bonus! Try to make a plot of each data point versus day where day zero is the date the plant entered the chamber. Color code by variety. And facet_wrap by Treatment!

## N leaves and stem length

For only the chamber data show:

1. Calculate average leaves gained (or lost) from number when individual entered chamber; do the same for stem length. Then plot the results as dotplot or boxplot by treatment.

2. n leaves and stem length by time (again: Try to make a plot of each data point versus day where day zero is the date the plant entered the chamber. Color code by variety and facet_wrap by Treatment).

## Soil moisture

Dotplot and boxplots by treatment. 