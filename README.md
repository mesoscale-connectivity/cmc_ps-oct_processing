# Center for Mesoscale Connectomics PS-OCT Processing Pipeline

The code in this repository is used to process Polarization-Sensitive OCT data of whole macaque brains collected for the Center for Mesoscale Connectomics.
Results from this pipeline can be viewed and downloaded from [Brainlife.io](https://brainlife.io/pub/CMC#tab-ps-oct).

# The following instructions are a work in progress. Errors are expected.
## Pre-processing Pipeline
Pipeline requirements: MatLab R2019a or newer.

The pre-processing pipeline contained under the matlab_processing folder corrects for system polarization artifacts, intensity roll-off, and depth-dependent signal attenuation.
This pre-processing pipeline can be run as follows:
First, use the `prep.py` script to generate the necessary Matlab wrapper script.
```
python3 prep.py --csv-file <MONKEYNAME.csv> --slicenum <SLICE_NUMBER> --enface_vs_3dtile <enface or 3dtile>
```
Example:
```
python3 prep.py --csv-file Moe.csv --slicenum 127 --enface_vs_3dtile enface
```
The result is a file named as `slice_{SLICE_NUMBER}_wrapper.m` and contains all the necessary options for the Matlab pre-processing code. \n
The following options in this file will need to be manually changed:
```
P.dir = '/path/to/input/data/'
P.Sdir = '/desired/output/path/'
P.DCf1 = '/path/to/cloned/repo/matlab_processing/{MONKEY_NAME}_W_Ch1_shifted.dat`
P.DCf2 = '/path/to/cloned/repo/matlab_processing/{MONKEY_NAME}_W_Ch2_shifted.dat`
```

This wrapper is then used to run the Matlab pre-processing pipeline.
```
matlab -r "run('slice_{SLICE_NUMBER}_wrapper.m'); exit"
```

This entire process can be run and generated on a Slurm-based system by modifying the example Slurm file under `slurm/pre_processing_example.sh`
