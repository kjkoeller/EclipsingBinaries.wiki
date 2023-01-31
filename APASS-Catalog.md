# How Search Works

The program starts by taking a RADEC file that was produced by the program `AIJ` and producing an APASS catalog file from the `catalog_finder` function. Then compares the two files together to produce a new file that has Johnson B, Johnson V, and Cousins R filter values with corresponding errors. Once this new file has been created, the program compares the RA and DEC of the AIJ file and APASS file to produce an overlay with both file targets represented by circles in differing colors.

## Catalog Finder

Takes a RA and DEC input that the user enters and searches through the Vizier APASS catalog `II/336/apass9` in a 30 arcmin box around the coordinates entered. The program then gathers RA, DEC, Johnson B, Johnson V, g', r', and all their corresponding errors. Output text file goes into the `cousins_r` function.

## Cousins R

Takes all filter values and errors to calculate the Cousins R filter value and errors. If a filter is missing from the Vizier catalog then then replaces the Cousins R value with 99.999 as this value is seen as empty in `AIJ`. 

This section uses `numba` to utilize GPU acceleration to ever so slightly increase the speed of the calculations. Does not significantly increase the amount of time as there are not too many calculations to do.

## Comparison Selector

Once the Cousins R function has finished, takes the RADEC file and the output from the `cousins_r` function, to output the RA, DEC, Johnson B, Johnson V, Cousins R, and their corresponding errors. This program also determines which stars are the same across both files. The way it does this, is compares the angular distance between coordinates and only selects the ones that are very very close to each other (less than 0.025 degree separation).

Now this could easily miss some potential comparison stars and that is why the program outputs the entire 30 arcmin list for potential use.

Both these files are outputted to the `overlay` function to display the two files onto a science image.

## Overlay

Requires the user to enter a file pathway to science images and to select an image to used to overlay the RA and DEC coordinates of objects. Once the image is selected there are numerous commands that set up the overlay onto the image.

Green circles indicate the AIJ objects and red indicate APASS comparison stars.