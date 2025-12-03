# spectra-playground

A minimal sandbox for downloading a MaNGA galaxy data cube and preparing it for spectral analysis and machine-learning workflows (PyTorch-based).

## Step 1 — Download a sample MaNGA datacube
Create a directory and fetch one example galaxy (plate-ifu: 7443-12703):
```bash
mkdir -p manga && cd manga
wget https://data.sdss.org/sas/dr17/manga/spectro/redux/v3_1_1/7443/stack/manga-7443-12703-LOGCUBE.fits.gz
```
To get the MaNGA data sample.

Step 2:

Install minimal packages:
```bash
pip install astropy numpy scipy matplotlib pysynphot ppxf vorbin specutils lmfit torch tqdm
```
