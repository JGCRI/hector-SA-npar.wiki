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

## How to change the repository name from hector-SA-2par to hector-SA-4par or hector-SA-*n*par

I don't know. At the time I created the repository we were working with 2 hector parameters hence the name. After I transferred the ownership of the repository to JGCRI account I lost the control of changing repository name although now we are working with 4 parameters. -- LY

  
