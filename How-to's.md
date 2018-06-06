# A Collection of How-to's

## How to use other RCP scenarios rather than RCP8.5

Due to the design of the workflow, the routines do not have a selection mechanism for different scenarios -- in other word, the system takes whatever got fed into. So the running scenarios is solo based on to the hector input ini file template stored in the `./input` folder. Multiple templates for different scenarios can exist in the folder at the same time, but the desired template to generated 'real' hector input file should be specified in the script `B.ini_generation_and_pic_run.R`. 

## How to build hector on PIC  

There might be multiple approaches to finish the job but below is the one worked for me. -- LY
 
```sh
# log onto PIC

# load gcc and set environmental variables
$ module load gcc/5.2.0
$ export BOOSTROOT=/pic/projects/GCAM/GCAM-libraries/include
$ export BOOSTLIB=/pic/projects/GCAM/GCAM-libraries/lib/boost

# clone hector repository
$ git clone [hector_repository_url]

# start building
$ cd ./hector
# switch branch if you want
# $ git checkout dev_doeclim
$ make hector 

# run hector 
# VERY IMPORTANT: run hector from main directory or no output will be generated!
$ ./source/hector ./input/hector_xx.ini
```

## How to use a different Hector version
The project is set up to work with Hector version 2. If you would like to work with a different Hector version or Hector branch it *can* be as easy as checking out the desired branch and rebuilding the new Hector to use during the standalone or Hector-GCAM runs. However if the new version of Hector has updated the ini file the following changes *must* be made. 

1. **part_1/B.ini_generation_and_pic_run.R** contains a chunk of code that looks like... 

```
ini_name <- paste0( run_name, '.ini' )
ini_file_path_name <- paste0( './int-out/', ini_name )
ini_file <- file( ini_file_path_name )
temp_ini <- ini_template 
temp_ini[ 4 ] <- paste0( "run_name=", run_name )
temp_ini[ 76 ] <- paste0( 'beta=', beta, '     \t; 0.36=about +20% @2xCO2' ) 
temp_ini[ 77 ] <- paste0( 'q10_rh=', q10, '\t\t; respiration response Q10, unitless' )
temp_ini[ 158 ] <- paste0( 'S=', s, ' \t\t\t\t; equilibrium climate sensitivity for 2xCO2, degC' )
temp_ini[ 159 ] <- paste0( 'diff=', diff, '\t\t\t; ocean heat diffusivity, cm2/s' )
writeLines( temp_ini, ini_file )
close( ini_file )
```
The x in `temp_ini[ x ]` refers to the line number in the ini file. Sometimes when the ini file is changed these line numbers change, make sure that line numbers in the code correctly reflect the new ini file. If not please change `x` in `temp_ini[ x ]` to reflect that line's new position in the ini file, otherwise Hector/GCAM may break. 

*If **part_1/B.ini_generation_and_pic_run.R** did not need to be updated you are done and can stop here, otherwise continue to part 2.*

2. **part_2/B.hector-gcam_ini_xml_maker.R** like step 1, this code will also contains `temp_ini[ x ]` calls, update `x` so that it reflects the new ini file structure. 

3. **input/hector-gcam_template.ini** replace this ini file with the new hector-gcam.ini file. You will also have to change the relative paths for the emission files. Since **part_2/B.hector-gcam_ini_xml_maker.R** writes the ini files to `gcam-parallel/input/climate/sub_dir` all of the relative paths in the template ini file will need to be changed from `./csv` to `./../csv`