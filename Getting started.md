## Download the code
**MEPFeatX** is available in GitHub via [https://github.com/NeuromodulationUEF/MEPFeatX](https://github.com/NeuromodulationUEF/MEPFeatX). Use git command to clone or **Download ZIP** to download the toolbox.

```git
git clone https://github.com/NeuromodulationUEF/MEPFeatX.git
```

![gitclone](figures/gitclone.png)
## Setup MATLAB
Open MATLAB and go to the folder containing MEPFeatX code. Then, create a *\\data* directory, which we will place the data (including MEP dataset and metadata), and the onset threshold table. Once the directory is ready, the user can proceed to [Deployment](Deployment) for the analysis.

![data_folder](figures/data_folder.png)
### MEP datasets
MEPFeatX requires the input dataset in the format of MATLAB .m file. The dataset should be stored under *meps* matrix, where its rows contain each response. 
>For example, here we have ID001.m contains *meps* matrix of 152 responses with 451 samples in each response, i.e. its time spans from -50 ms to 100 ms.

![mepsmat](figures/meps.png)

### Metadata table
Create a *metadata_table.xlsx* to have the same template as follows.

![metadata_table](figures/metadata_table.png)

**MEPFeatX** runs solely on the dataset listed in the metadata table. 
>The metadata will later be used to create a comprehensive table of all features extracted along with these metadata.

![features_table](figures/features_table.png)

### Onset thresholds table
This table contains the predefined thresholding range for MEP onset recording for 4 types of muscles and two age groups (Child, Adult). 

> The value is suggested based on trials and errors, so the user should change these values if necessary.

![onset_threshold_table](figures/onset_threshold_table.png)
