To help you with utilizing **MEPFeatX** in your analysis pipeline, a suggested workflow is written the script `main.m`.

![workflow](figures/workflow.png)

> Please ensure the system meet the [System requirements](https://github.com/NeuromodulationUEF/MEPFeatX/wiki/System-requirements) for running **MEPFeatX**.

To deploy this package, first edit `dir_root` variable in `main.m` to the current location of the package.

```MATLAB
  dir_root = 'D:\MEPanalyzer\';
```

The package must first be verified before using a new system. Refer to [Package verification](https://github.com/NeuromodulationUEF/MEPFeatX/wiki/Package-verification) for more details.

Configuration parameters, such as sampling frequency and visualization parameters, must also be customized according to your study. Afterwards, you can proceed on extracting MEP features and perform further analysis.

In addition, the main script provides the template to perform feature extraction on one dataset, or all dataset in the *data/* folder. Extracted features and figures are saved to the *analysis_xxxxxx/* folder, while logs of each extraction run are saved to the *logs/* folder. Refer to [Feature extraction](#Feature%20extraction) for more details.

Finally, `create_feature_table.m` script will combine these features file with metadata table provided along with the package, and create a table that the user can use for further analysis. For example, `plot_feature_boxplots.m` script will visualize the boxplots of each feature based on predefined categories.  **MEPFeatX** package contains also R notebooks on the analysis for specific paradigms. Refer to [Further analysis](#Further%20analysis) for more details.

***
# Feature extraction

```MATLAB
extract_features_[paradigm](config, file_name)
```
`extract_features.m` and `extract_features_[paradigm].m` functions extract MEP features from the input dataset. It first visualizes the whole dataset, and then extracts features, visualizes and saves figures to the *analysis_xxxxxx*/ folder.

* Notes:
  * This function create new directories to save outputs based on the file name. 
  * MEP dataset should have rows as samples, and column as a stack of trials.
  * The length of time *t* must be equal to the number of samples in response. If not, either re-config *t* in `get_threshold_value.m`, or prepare MEP dataset to desired length.

* Inputs:
  * config:     config file for controlling the feature extraction
  * file_name:  MEP dataset either in MAT-file or ASCII-file.

* Output: All outputs of this function are saved to the *analysis_xxxxxx/* folder.
  * features:   saved in MAT-files under the *features/* subfolder, and
  * figures:    saved in PNG-files under *figures/file_name* subfolders

***

## Extract features from one dataset

```MATLAB
%% Perform feature extraction on one dataset
disp(repmat('=', 1, 100))
disp('Perform feature extraction on one dataset')
file_name = 'ID09.mat';

time_now = char(datetime('now', 'Format', 'yyyyMMdd_HHmmSS'));
config = make_config(dir_root);
diary([config.path_log 'MEPFeatX_CO_analysis_' file_name(1:end-4) '_' time_now '.txt'])
tic

% Read onset table and metadata table
onset_threshold = readtable(config.onset_threshold, 'ReadRowNames',true);
metadata = readtable(config.metadata);

cur_metadata = metadata(contains(metadata.MEPs, file_name),:);

% Use the dataset's metadata to get threshold value from onset table
config = get_threshold_value(onset_threshold, ...
    cur_metadata.AgeGroup, cur_metadata.Muscle, config);
% config.plotIt = 1; % set to 1 to plot all MEP figures
% config.thresholds.t = -50:1/config.fs:150; % ID07 time vector from -50ms to 150ms

% change the template suitable for the paradigm if needed
extract_features_RC(config, file_name)

toc
diary off
```

### Configure parameters

The configuration parameters, such as sampling frequency and visualization parameters, must be customized properly in `make_config.m` and `get_threshold_value.m`before the feature extraction, or temporarily in the main code. For example, change `config.plotIt` to 1 will demand **MEPFeatX** to plot all MEPs from the analyzed dataset.

### Load onset threshold table

**MEPFeatX** will look for the threshold value for MEP onset in a look-up table based on the subject’s age group and target muscle. In our sample, the metadata table (*data/metadata.xlsx*) provides these information for sample datasets.

The script `get_threshold_value.m` reads on the latency_threshold.xlsx in the _data/_ folder, and outputs the thresholding value based on the provided information of the subject's age group, targeted muscle, and the sampling frequency.

Afterwards, you can run `extract_features.m` or `extract_features_[paradigm].m`. 

>(1) For the current version, the input dataset must be in MAT-file. It must have rows as samples, and column as a stack of trials.
>(2) The length of time (t) must be equal to the number of samples in. If not, either re-config (t) in configuration, or prepare MEP dataset to desired length.

***

## Extract features from all datasets listed in metadata table

```MATLAB
%% Run all datasets listed in metadata table
time_now = char(datetime('now', 'Format', 'yyyyMMdd_HHmmSS'));
config = make_config(dir_root);
diary([config.path_log 'MEPFeatX_CO_analysis_' time_now '.txt'])
tic
disp(repmat('=', 1, 100))
disp('Perform feature extraction on all datasets listed in the metadata table')

% Read onset table and metadata table
onset_threshold = readtable(config.onset_threshold, 'ReadRowNames',true);
metadata = readtable(config.metadata);

% for k = 1:height(metadata)
% Comment the above line and uncomment three following lines to run MEPFeatX in parallel mode    
parfor k = 1:height(metadata)
    config = make_config(dir_root);
    config.plotIt = 1;

    % load metadata of the dataset
    cur_metadata = metadata(k,:);

    disp(repmat('=', 1, 50))
    file_name = cur_metadata.MEPs{:};
    if isempty(file_name)
        disp('No available information on the current dataset')
        continue
    end

    disp(file_name)
      
    % base on metadata to get threshold value
    config = get_threshold_value(onset_threshold, ...
        cur_metadata.AgeGroup, cur_metadata.Muscle, config);

    % Run feature extraction based on the dataset's paradigm

    if contains(cur_metadata.Paradigm, "LICI")
        extract_features_LICI(config, file_name)
    elseif contains(cur_metadata.Paradigm, "RS")
        extract_features_RS(config, file_name)
    elseif contains(cur_metadata.Paradigm, "SICF")
        extract_features_SICF(config, file_name)     
    elseif contains(cur_metadata.Paradigm, "RC")
        extract_features_RC(config, file_name)    
    elseif contains(cur_metadata.Paradigm, "Single")
        extract_features_singlePulse(config, file_name)
    else
        extract_features(config, file_name)
    end
end

% Create feature table for further analysis
disp(repmat('=', 1, 100))
disp('Create a table for MEP features')

config = make_config(dir_root);
create_feature_table(config)

toc
diary off
```

The above code demonstrates how to implement **MEPFeatX** to extract MEP features from a set of datasets, which are listed in the metadata table. The code has been written such that it can run in parallel mode using `parfor`, which is particularly useful when you try to plot MEPs from a large sample set.

**MEPFeatX** provides templates for a number of specific paradigms, such as long-interval intracortical inhibition (LICI) and repetition suppression (RS). You can find detail explanation on these templates in [Use cases](https://github.com/NeuromodulationUEF/MEPFeatX/wiki/Use-cases).

Then, the script `create_feature_table.m` combines all the feature sets located in *analysis_xxxxxx/features/* folder into a comprehensive table, which can be used later for further analysis.

## Further analysis

**MEPFeatX** provides a script, `plot_feature_boxplots.m`, to plot boxplots of MEP features in each subcategory, and save these to the *analysis_xxxxxx/stat/* folder.

```MATLAB
%% Plot feature boxplots for each subcategory
disp(repmat('=', 1, 100))
disp('Plot feature boxplots')
config = make_config(dir_root);
plot_feature_boxplots(config, 'Session')
plot_feature_boxplots(config, 'Muscle')
plot_feature_boxplots(config, 'SequenceType')
```

 **MEPFeatX** package contains also R notebooks on the analysis for specific paradigms.