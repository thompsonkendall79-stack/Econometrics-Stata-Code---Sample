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

	   // using "401K.DTA"Gold

/* PART C
The data in 401K are a subset of data analyzed by Papke (1995)
to study the relationship between participation in a 401(k) pension plan and the
generosity of the plan. The variable prate is the percentage of eligible workers with
an active account; this is the variable we would like to explain. The measure of
generosity is the plan match rate, mrate. This variable gives the average amount
the firm contributes to each worker's plan for each $1 contribution by the worker.
For example, if mrate = 0.50, then a $1 contribution by the worker is matched by a
50-cent contribution by the firm.
Using data in the 401K- 

Q1: Find the average participation rate and the average match rate in the sample of plans 

Q2: Now, estimate the simple regression equation and report the results along with the sample size and R2
Q3: Interpret the intercept in the equation - interpret the coefficient on mrate. 
Q4: Find the predicted prate when mrate = 3.5. Is this a reasonable prediction?
Q5: How much of the variation in prate is explained by mrate?
*/

describe

codebook prate // mean = 87.36 with a standard deviation of 16.71
codebook mrate // mean = 0.73 and standard deviation = 0.77 

reg prate mrate // the equation is prate= 5.86(mrate)+ 83.07. the r-squared is 0.074

display 5.86*3.5+ 83.07 // 103.58 

// r squared ~ 74% of the variation in prate can  be explained by mrate 

//now using use "GPA1.DTA"
/* 
PART D 
Use the data in GPA1 to answer these questions. It is a sample of
Michigan State University undergraduates from the mid-1990s, and includes current
college GPA, colGPA, and a binary variable indicating whether the student owned
a personal computer (PC).

1. How many students are in the sample? Find the average and highest college
GPAs. How many students owned their own PC?

2. Estimate the simple regression equation colGPA = β0 +β1PC +u, and report
your estimates for β0 and β1. Interpret these estimates, including a discussion
of the magnitudes.

3. What is the R-squared from the regression? What do you make of its magni
tude? Does this finding imply that owning a PC has a causal effect on colGPA?
Explain
*/

des 

codebook hsGPA
codebook colGPA
//there are 141 students in this dataset. The average college GPA is 3.0567 and the highest GPA is a 4.0. 

codebook PC // 56 students had their own PC 

reg colGPA PC // the equation is coolGPA= 2.98+0.1695(PC), R-squared = 0.0500. stat sig 1%. 





log close       // closes the log file //


