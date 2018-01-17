# A Collection of How-to's

## How to use other RCP scenarios instead of RCP8.5?

Due to the design of the workflow, the routines do not have a selection mechanism for different scenarios -- in other word, the system takes whatever got fed into. So the running scenarios is solo based on to the hector input ini file template stored in the `./input` folder. Multiple templates for different scenarios can exist in the folder at the same time, but the desired template to generated 'real' hector input file should be specified in the script `B.ini_generation_and_pic_run.R`. 

 

