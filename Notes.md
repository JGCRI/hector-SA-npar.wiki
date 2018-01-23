# A Collection of Notes

## What's in the repository and what's not 

What's in the repository (everything is listed and should be updated for every commit): 

```text
As for 01/23/2018 

hector-SA-2par/
|--- .gitignore
|--- code/
|    |--- A.parameter_combination_generation.R
|    |--- B.ini_generation_and_pic_run.R
|    |--- B_jobscript.sh
|    |--- C.hector_output_cleanup.R
|    |--- D.1.temperature_observation_processing.R
|    |--- D.2.temperature_hector_processing.R
|    |--- D.3.temperature_filtering.R
|    |--- E.1.cdiac_observation_processing.R
|    |--- E.2.flux_hector_processing.R
|    |--- E.3.flux_filtering.R
|    |--- F.1.cdiac_growth_processing.R
|    |--- F.2.growth_hector_processing.R
|    |--- F.3.growth_filtering.R
|--- diag-out/
|    |--- beta vs q10.jpeg
|    |--- beta vs s.jpeg
|--- docs/
|    |--- workflow.pptx
|--- input/
|    |--- selected_output_variables.csv
|    |--- template_hector_rcp85.ini
|    |--- observations/
|    |    |--- globaltemps.xlsx
|    |    |--- Global_Carbon_Budget_2016_v1.0.xlsx
|    |    |--- HadCRUT4.csv
|--- int-out/ 
|    |--- .gitignore
|    |--- A.par4_combinations.csv
|    |--- archives/
|    |    |--- A.par2_combinations.csv
|    |    |--- A.par3_combinations.csv
```

What's not in the repository:
Intermediate output files since `B.*` script. 

But why the file `A.par4_combinations.csv` -- the output of script `A.parameter_combination_generation.R` -- is committed and comes with the repository? 

Please continue to read to next section. 

## Do I need a fresh run from the first script to the last? 

No. Because the the values in file `A.par4_combinations.csv` are randomly generated and will be different every time you run the script `A.parameter_combination_generation.R`. As a team work you do not want something essential is often changing. So, for all the work after `A.*` script should read in the existing `A.par4_combinations.csv` as the input file. The repository includes the script `A.parameter_combination_generation.R` only to demonstrate the quasi-random generator we used and in case we want to change parameter ranges, in that case you will need to re-run the script `A.parameter_combination_generation.R` to get the updated `A.par4_combinations.csv`.  

## Which hector version should I use? 

As for 01/23/2018, the hector branch `rc2.0.0` shoud be used for `hector-SA-2par`. 

## The hector ini file template (01/23/2018)

The template ini file `template_hector_rcp85.ini` is derived from default input file `hector_rcp85.ini` from hector with two changes: 

(1) the file name has been changed from `hector_rcp85.ini` to `template_hector_rcp85.ini`. 

(2) the `endDate=` has been changed from 2300 to 2100. 

(The volcanic forcing is turned on as default so no need to change.)
