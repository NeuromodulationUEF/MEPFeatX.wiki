
```MATLAB
extract_features_[protocol](config, file_name)
```
*extract_features.m* and *extract_features_[protocol].m* functions extract MEP features from the input dataset. It first visualizes the whole dataset, and then extracts features, visualizes and saves figures to the *analysis_xxxxxx* folder.

* Notes:
  * This function create new directories to save outputs based on the file_name. 
  * MEP dataset should have rows as samples, and column as a stack of trials.
  * The length of time *t* must be equal to the number of samples in response. If not, either re-config *t* in get_threshold_value.m*, or prepare MEP dataset to desired length.

* Inputs:
  * config:     config file for controlling the feature extraction
  * file_name:  MEP dataset either in MAT-file or ASCII file.

* Output: All outputs of this function are saved to the *analysis_xxxxxx* folder.
  * features:   saved in MAT-files under the *features/* subfolder, and
  * figures:    saved in .png under *figures/[file_name]* subfolders

### Feature extraction for single-pulse sequences

```MATLAB
extract_features_singlePulse(config, file_name)
```
![singlePulse](reference/analysis/figures/ID01/main_plot.png)


### Feature extraction for LICI sequences

```MATLAB
extract_features_LICI(config, file_name)
```
![LICI](reference/analysis/figures/ID02/main_plot.png)
extract_features_LICI.m is the modified script of extract_features.m for long-interval cortical inhibition (LICI) sequences. This sample dataset contains 20 bursts, each has two pulses. The script first groups and visualizes the first pulses and the second pulses, then extracts and visualizes features.
 
* Notes:  Pulse order and pulse group should be edited according to the LICI protocol if different.

### Feature extraction for RS sequences
```MATLAB
extract_features_RS(config, file_name)
```
![RS](reference/analysis/figures/ID03/main_plot.png)

extract_features_RS is the modified extract_features.m for repetition supression (RS) sequences. The sample dataset contains 20 bursts, each has four pulses at 120% rMT delivered 1 s apart.  The script first groups and visualizes the first pulses and the second pulses, then extracts and visualizes features.

* Notes:
  * Pulse order and pulse group should be edited according to the stimulation protocol. 
  * In analysis of RS sequences and pair-pulse TMS, such as LICI, if the first pulse is failed to elicit any response, the whole group must be discarded.

### Feature extraction for SICF sequences
```MATLAB
extract_features_SICF(config, file_name)
```
![SICF](reference/analysis/figures/ID04/main_plot.png)

extract_features_SICF is the modified extract_features.m for short-interval cortical facilitation (SICF) sequences. There are three sample SICF datasets. Each contains 20 bursts, each has two pulses at delivered 1.4-7.0 ms apart. The script first groups and visualizes the first pulses and the second pulses, then extracts and visualizes features.

