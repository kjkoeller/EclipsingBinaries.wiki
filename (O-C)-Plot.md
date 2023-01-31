# Basics

This program takes the output from Dr. Robert Berrington's (Berrington) `find\_minimum` program that allows the user to calculate minimums from light curves. Calculates `(O-C)` and errors from either BSUO/SARA data or TESS data.

## Basic Values to Enter

The user starts by entering the Epoch value, Epoch error, and period. Once those are entered the program asks the user to enter the file pathway for the `find\_minimum` output file.

## Calculations

To get the exact eclipse number, it takes the observed value and subtract the Epoch value from that and divides by the period. In order to estimate the eclipse number, uses the `round` function built into Python and multiples the exact eclipse number `round(E_act *2)` and then divides this by 2. To get the calculated time of minimum, adds the Epoch number to the estimated eclipse number multiplied by the period `T0 + (e_estimate*period)`. 

The `(O-C)` value is calculated by subtracting the calculated from the observed time of minimum with only 4 decimal places. The error is the observed error from the `find\_minimum` squared and added to the Epoch error squared and the addition square rooted `sqrt(T0_err**2 + err**2)`.

## BSUO Data

The way the program uses BSUO data is by averaging the three filters together (Johnson B, Johnson V, and Cousins R) as the minimums are offset by only at most 1-2 minutes. Once all the `(O-C)`'s are calculated and respective errors are found, the program outputs Minimums, Eclipse #, (O-C), and (O-C) error into a file that the user can specify. 

## TESS Data

This is much simpler to calculate as there is no need or purpose for averaging. 

## Combined Data

If the user has done both BSUO/SARA data and TESS data or some other `(O-C)` data, the user can combine all of them into a single plot. The way the plot works is, is the program plots all `(O-C)` data as the y-axis and the eclipse number as x-axis with a difference in data point shapes/color. Green squares represent secondary eclipses and blue circles represent primary eclipses. 

The program also asks the user what polynomial order they want to fit. Standard practice is to have either a linear fit (poly=1) or quadratic fit (poly=2) but the user can theoretically enter as high a number as they want. After they enter a polynomial value, the program plots all polynomial values from 1 up to that number. 

Once that image has been closed the program produces another plot that shows the highest polynomial number line fit on the top panel and the lower panel shows residuals of the data with that fit. The program also outputs regression tables in latex to show intercepts and coefficients in from of the x values. 