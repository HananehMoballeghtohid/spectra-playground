# spectra-playground

A minimal sandbox for downloading a MaNGA galaxy data cube and preparing it for spectral analysis and machine-learning workflows (PyTorch-based).

## Step 1 — Download a sample MaNGA datacube
Create a directory and fetch one example galaxy (plate-ifu: 7443-12703):
```bash
mkdir -p manga && cd manga
wget https://data.sdss.org/sas/dr17/manga/spectro/redux/v3_1_1/7443/stack/manga-7443-12703-LOGCUBE.fits.gz
```
This file contains the full 3D IFU datacube (wavelength × y × x) for this galaxy.

## Step 2 — Install required Python packages
Install the minimal scientific and spectral-analysis libraries:
```bash
pip install astropy numpy scipy matplotlib pysynphot ppxf vorbin specutils lmfit torch tqdm
```
