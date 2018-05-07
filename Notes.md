# A Collection of Notes

## What's in the repository and what's not 

What's not in the repository:
Intermediate output files since `B.*` script an any processed observational data. 

But why the file `A.par4_combinations.csv` -- the output of script `A.parameter_combination_generation.R` -- is committed and comes with the repository? 

Please continue to read to next section. 

## Do I need a fresh run from the first script to the last? 

No. Because the the values in file `A.par4_combinations.csv` are randomly generated and will be different every time you run the script `A.parameter_combination_generation.R`. As a team work you do not want something essential is often changing. So, for all the work after `A.*` script should read in the existing `A.par4_combinations.csv` as the input file. The repository includes the script `A.parameter_combination_generation.R` only to demonstrate the quasi-random generator we used and in case we want to change parameter ranges, in that case you will need to re-run the script `A.parameter_combination_generation.R` to get the updated `A.par4_combinations.csv`.  

## code/run-all.R
This script outlines the order the scripts from the `code` dir should be run in. You will not be able to source this script and run all of the project code since part 1 B and portions of part 2 need to be run on pic. However this script is helpful for ensuring a constant observation filtering process and for getting a general idea of the order the scripts should be run in.


## Which hector version should I use? 

As for 05/07/2018, the hector branch `master` should be used for `hector-SA-2par`. 

## The hector ini file template (05/07/2018)

The template ini file `template_hector_rcp26.ini` is derived from default input file `hector_rcp26.ini` from hector with two changes: 

(1) the file name has been changed from `hector_rcp26.ini` to `template_hector_rcp26.ini`. 

(2) the `endDate=` has been changed from 2300 to 2100. 

(The volcanic forcing is turned on as default so no need to change.)
