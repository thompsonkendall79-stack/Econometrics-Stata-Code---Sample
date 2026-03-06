# Econometrics-Stata-Code---Sample
Collection of very basic econometric sample code. 

```stata code
* Start log file
cap log close      // closes any log file that was previously left open //
log using "Log Population Race.smcl", replace  // creates the log file name to be used in this case: Log Population Race // 


**************
*Reading data*
**************

use "population_race.dta", clear


***********								
*Questions*
***********


/* What are the number of observations and variables in the data? */

desc		                 // Description of data, shortcut for describe //


/* Which variables are numerical versus strings? */

desc		                 // Description of data, shortcut for describe //


/* Which variables have missing observations? */

mdesc		                 // Description of missing data //


/* What is the unit of observation? */

sort state year // Sort your data. In this case, sort it by state and then year. //

browse // View your dataset //


/* What is the mean and median number of Non-Hispanic White persons in Vermont? */

sum pop_white_nh if state=="VERMONT", det


/* What is the number of Non-Hispanic Black persons in New York in 2020? */

tab pop_black_nh if state=="NEW YORK" & year==2020


/* Generate a new variable ``tot_pop" with the total population in each state and year, across all racial and ethnic groups. */

gen double pop_tot=pop_white+pop_black+pop_asian+pop_aian


/* What is the percentage change in the total population in Nevada between 1990 and 2020? */

tab pop_tot if state=="NEVADA" & year==1990
tab pop_tot if state=="NEVADA" & year==2020

disp  ((3138259 - 1220695)/1220695)*100


/* Use the ``collapse (sum)'' command to generate a new sample with the total U.S. population in each year, overall and for each race. */ 


collapse (sum) pop_white pop_black pop_asian pop_aian pop_tot, by(year)

/* Use the ``twoway connected'' command to generate a graph that plots the total U.S. population over time */


twoway (connected pop_tot year, msymbol(O)  lpattern(line) mcolor(black) lcolor(black)), ///
xtitle("Year", size(medlarge)) ytitle("Number of persons", size(medlarge))  title("U.S. Population", color(black) size(large)) ///
xscale(range(1990 2020)) xlabel(1990(5)2020,nogrid valuelabel angle(360)) ylabel(, valuelabel angle(h) format(%10.0f))

	   


log close       // closes the log file //


