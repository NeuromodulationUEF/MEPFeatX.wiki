
# MEPFeatX

Automated Feature Extraction for Motor-evoked potential (MEP) in Transcranial Magnetic Stimulation (TMS). The package was tested on MEPs recorded in seven different stimulation paradigms; sample datasets and primed templates for feature extraction were also provided. This package aids the research work related to MEP by automatically extracting important MEP features, allowing its users to evaluate the responses reliably, and reproduce the pipeline for their own use.

![Features](reference/analysis/figures/ID10_2/1.png)
## Deployment

The workflow for MEP feature extraction are suggested in the *main.m* script. To deploy this package, first edit *dir_root* variable in *main.m* to the current location of the package.

```bash
  dir_root = 'D:\MEPanalyzer\';
```
Then run the script *main.m*
```bash
  main.m
```

The script will first create a configuration file for the deployment, and verify the output of the package in the new system (*verify_functionality.m*).

The main script provides the template to perform feature extraction on one dataset, or all dataset in the *data/* folder. The extracted features are then saved to *analysis_xxxxxx/* folder. Any MEP dataset can be inputted to *extract_features.m*. For higher level of visualization, four use cases of MEPFeatX are included in the *use_cases/* folder that the user can utilize.

The features and figures are saved to the *analysis_xxxxxx/* folder. Logs of each extraction run are saved to the *logs/* folder.

The *create_feature_table.m* script will combine these features file with metadata table provided along with the package, and create a table that the user can use for further analysis. For example, *plot_feature_boxplots.m* script will visualize the boxplots of each feature based on predefined categories.