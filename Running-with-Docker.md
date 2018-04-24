Similar to running on the metal.

1. cd into directory containing antsreg.py
2. ```mkdir in out && chmod 777 out ```
3. Copy 3D images into directory in. These images must be 3D and can have *.nii or *.nii.gz extension or be a folder of DICOM images.
4. Change fixed image name to be full file name of the fixed image in the in folder, including file extension. Use slow of fast mode depending on output desired. Set to fast for quick registration; set to slow for better quality registration.

open two terminals (or the number corresponding to NUMBER_OF_WORKERS). Run the following script in both terminals.

```
docker run -v $(pwd)/in:/incoming -v $(pwd)/out:/outgoing   \
        -e NUMBER_OF_WORKERS='2' -e CPU_LIMIT='4000m'       \
        chris210634/pl-antsreg antsreg.py                   \
        /incoming /outgoing -f sample-0006 -s slow
```