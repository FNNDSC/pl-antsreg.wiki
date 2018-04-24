This should be done for testing only. 

Test script:
```
export ANTSPATH=/home/chliao/bin/ants/bin          # location of ANTs binaries
export NUMBER_OF_WORKERS=2
export CPU_LIMIT="4000m"                           # ANTS will start number of threads accorginly
python3 antsreg.py in out -f <fixed image name> -s <slow or fast>
```
This script must be run in the director where antsreg.py is. Follow the following steps.
1. cd into directory containing antsreg.py.
2. ```mkdir in out && chmod 777 out```
3. Copy 3D images into directory in. These images must be 3D and can have *.nii or *.nii.gz extension or be a folder of DICOM images.
4. Edit the bash script so that ANTSPATH points to the actual location of ANTS binaries. Change fixed image name to be full file name of the fixed image in the in folder, including file extension. Use slow of fast mode depending on output desired. Set to fast for quick registration; set to slow for better quality registration.

open two terminals (or the number corresponding to NUMBER_OF_WORKERS). Run the script in both terminals.