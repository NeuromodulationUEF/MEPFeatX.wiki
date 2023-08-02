The package must be verified before first use in a new system by running the script `verify_functionality.m`. This script extracts feature values from sample datasets and compares them to the referenced feature values, which was previously extracted and verified. Both sample datasets and their feature set are provided with the package.

After downloading, first change the variable `dir_root` in `main.m` to the current folder. Then run the script `verify_functionality.m` and check the verification log in the _reference/_ folder, if the new feature set is similar to the referenced value.

>The parameters in `make_config.m` must be kept default for the package verification.

```MATLAB
%% Verify the toolbox before the first use
disp(repmat('=', 1, 100))
config = make_config(dir_root);
time_now = char(datetime('now', 'Format', 'yyyyMMdd_HHmmSS'));
diary([config.path_ref 'verifying_MEPFeatX_' time_now '.txt'])
verify_functionality
diary off
```

