`extract_features.m` is capable of extracting MEP features and their visuals, yet you may need more visuals and information for specific studies, such as in repetition suppression (RS) or intra cortical inhibition/facilitation using paired-pulse TMS. Therefore, **MEPFeatX** provides you `extract_features_[protocol].m` scripts, which are tailored for a specific protocols. Below are the guidance on how to implement these scripts on the provided samples and further analysis.

***

# Single-pulse TMS

The dataset *ID01.mat* contains 152 MEPs evoked by single-pulse TMS at 120% rMT, which are recorded from a hand muscle of a healthy adult. Applying `extract_features_singlePulse(config, file_name)` on this dataset yields a main plot of all MEPs (black lines), with their mean (red line) and their 95% confident intervals (red shading area).

```MATLAB
extract_features_singlePulse(config, file_name)
```
![singlePulse](figures/single_pulse_mainPlot.png)


***
# Feature extraction for LICI sequences

```MATLAB
extract_features_LICI(config, file_name)
```
![LICI](figures/LICI_mainPlot.png)

`extract_features_LICI.m` is the modified script of `extract_features.m` for long-interval cortical inhibition (LICI) sequences. This sample dataset contains 20 bursts, each has two pulses, 100 ms apart. The script first groups and visualizes the first pulses and the second pulses, then extracts and visualizes features.
 
>- Pulse order and pulse group should be edited according to the LICI protocol if different.
>- In analysis of RS sequences and pair-pulse TMS, such as LICI, if the first pulse is failed to elicit any response, the whole group must be discarded.

***
# Feature extraction for RS sequences
```MATLAB
extract_features_RS(config, file_name)
```
![RS](figures/RS_mainPlot.png)

`extract_features_RS.m` is the modified `extract_features.m` for repetition suppression (RS) sequences. The sample dataset contains 20 bursts, each has four pulses at 120% rMT delivered 1 s apart.  The script first groups and visualizes the first pulses and the later pulses, then extracts and visualizes features.

>Notes:
>- Pulse order and pulse group should be edited according to the stimulation protocol. 
>- In analysis of RS sequences and pair-pulse TMS, such as LICI, if the first pulse is failed to elicit any response, the whole group must be discarded.

***

# Feature extraction for SICF sequences
```MATLAB
extract_features_SICF(config, file_name)
```
![SICF](figures/SICF_mainPlot.png)
`extract_features_SICF.m` is the modified `extract_features.m` for short-interval cortical facilitation (SICF) sequences. There are three sample SICF datasets. Each contains 20 bursts, each has two pulses at delivered 1.4-7.0 ms apart. The script first visualizes the all MEPs in the dataset, then extracts and visualizes features.

