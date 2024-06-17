## Installing Dependency

### MLspike Toolbox

1.  Download the toolbox at [here](https://github.com/MLspike)

2.  Open MATLAB. Go to "Home" -\> "Set Path"

3.  Add the two folders (brick and spikes) to the path. Do not include sub-folders.

### Bio-Format Toolbox

1.  Download the toolbox `bfmatlab.zip` [here](https://downloads.openmicroscopy.org/bio-formats/7.0.0/artifacts/)

2.  Follow the installation instructions [here](https://bio-formats.readthedocs.io/en/v7.0.0/users/matlab/index.html)

3.  If the data set is big, you may need to [increase the Java Heap Memory](https://bio-formats.readthedocs.io/en/v7.0.0/developers/matlab-dev.html)

### Additional scripts

1.  Download the scripts from [Scripts](https://github.com/f-hamidlab/iGluSNFR3/tree/main/Scripts)

## Running the Script

1.  Open the script `multi_cell_activity_detection_pipeline.m`.

2.  Change the file path in the session "Defining parameters".

3.  Use `Run and Advance` to run the sections one by one. It is recommended to check if the default parameters apply to your data. For details of parameters used in each section, refer to [03 Data Processing](https://github.com/f-hamidlab/iGluSNFR3/wiki/03-Data-Processing).

4.  You may use the `Run` button if you are satisfied with the parameters.

## Citations

Cite [this paper](https://www.nature.com/articles/ncomms12190) for the spike train deconvolution algorithm MLspike.

Cite [this paper](https://pubmed.ncbi.nlm.nih.gov/20513764/) for using the Bio-Format toolbox.