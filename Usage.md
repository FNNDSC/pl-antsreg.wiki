the command to run this image plug-in in Docker is:

```
docker run -v $(pwd)/in:/incoming -v $(pwd)/out:/outgoing   \
        fnndsc/pl-antsreg antsreg.py            \
        /incoming /outgoing -f fixedImage.nii.gz
```

All input images must be in the input directory. Acceptable file extensions are .nii and .nii.gz. Folders of .dcm files are also acceptable. All other files are ignored. The image to be used as the fixed image should be specified using the -f argument. All other images are assumed to be moving and registered to the fixed image.

For each moving image, two images are generated: <prefix>Warped.nii.gz and <prefix>WarpedTiled.jpg. The NIFTI output is the result of the image registration. The JPEG file shows a tiled rendition of the 3D registered volume. 