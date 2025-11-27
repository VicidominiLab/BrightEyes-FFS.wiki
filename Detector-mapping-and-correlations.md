# Detector mapping

The following detector mappings are assumed. Use the following code to generate the mapping images shown below:

```python
from brighteyes_ffs.fcs.plot_corrs_scheme import plot_det_element_map
plot_det_element_map('nsparc')
plot_det_element_map('pda-23')
plot_det_element_map('airyscan')
```

<img width="250" height="250" alt="nsparc_nr" src="https://github.com/user-attachments/assets/9fb50f5d-4e7f-47fe-ba19-cb915d3dc725" />
<img width="250" height="250" alt="pda23_nr" src="https://github.com/user-attachments/assets/81e447ad-b7e2-43e3-a917-1004079d5c91" />
<img width="250" height="250" alt="airyscan_nr" src="https://github.com/user-attachments/assets/45d2739d-facc-4403-b867-1bf1f42e3905" />

# Commonly-used correlations

Each panel in each figure below represents a single ACF or CCF, or an average over multiple CCFs.

Legend:
* Colored detector element without arrow: autocorrelation of this element
* Colored detector element with arrow starting or ending there: cross-correlation between the two elements connected by the arrow
* Dark grey colored detector element: element not used for this specific ACF/CCF but it is used in other ACFS/CCFs in this type of analysis
* Light grey colored detector element: element is not used at all in this analysis

## Autocorrelations of all elements

Use *corrtype = 'all autocorrelations'* to calculate the autocorrelations of all detector elements.

```python
from brighteyes_ffs.fcs.corr_input_from_kw import get_corr_input
from brighteyes_ffs.fcs.plot_corrs_scheme import plot_correlations_microimage
from brighteyes_ffs.fcs.atimes2corrparallel import atimes_file_2_corr as correlate_file

det = 'nsparc' # or 'pda-23' or 'airyscan'
corrtype = 'all autocorrelations'
list_of_g, list_of_g_out, averaging = get_corr_input(corrtype=corrtype , det=det)

# graphic representation of what will be calculated (identical to images below)
plot_correlations_microimage(det, list_of_g, list_of_g_out, averaging, figsize=(4,4), savefig='my_figure.png')

# calculate correlations
G, time_trace = correlate_file(file, list_of_g, accuracy, split, time_trace, list_of_g_out, averaging)
```

<img width="250" height="250" alt="nsparc_autocorr" src="https://github.com/user-attachments/assets/632bea9a-7eae-4b31-89fe-f776adb3b717" />
<img width="250" height="250" alt="pda23_autocorr" src="https://github.com/user-attachments/assets/f9e349da-5fac-412f-b7e5-15cd09c7451e" />
<img width="250" height="250" alt="airyscan_autocorr" src="https://github.com/user-attachments/assets/1f192ead-c624-4af1-b8e3-ea6abfa79ce7" />

## Spot-variation FCS

Use *corrtype = 'spot-variation fcs'* or *corrtype = 'svfcs'* to sum over the following elements before calculating the autocorrelations. Suitable for checking the diffusion mode (free or anomalous, and which type of anomalous).

<img width="300" height="150" alt="nsparc_svfcs" src="https://github.com/user-attachments/assets/2341a9b5-b536-4364-a1d2-3fdd24edf814" />
<br>
<img width="300" height="150" alt="pda23_svfcs" src="https://github.com/user-attachments/assets/60fbde53-3999-4d9c-a594-325ad148a46f" />
<br>
<img width="300" height="150" alt="airyscan_svfcs" src="https://github.com/user-attachments/assets/3f9a8418-f644-4bdb-9823-d74f5c32f82d" />

## Spot-variation FCS - extended version

Use *corrtype = 'spot-variation fcs - extended'* or *corrtype = 'svfcs-ext'* to sum over the following elements before calculating the autocorrelations. Suitable for checking the diffusion mode (free or anomalous, and which type of anomalous).

<img width="400" height="100" alt="nsparc_svfcs_ext" src="https://github.com/user-attachments/assets/e9ec733b-a6bd-454f-8d7c-9be2cd71e39f" />  
<br>
<img width="400" height="100" alt="pda23_svfcs_ext" src="https://github.com/user-attachments/assets/91a5ebfc-5998-4208-8d8e-dfdc5ffaa058" />  
<br>
<img width="400" height="100" alt="airyscan_svfcs_ext" src="https://github.com/user-attachments/assets/32c528b4-cbdf-48ed-9e19-4cc8ee64ad68" />  

## Pair-correlation FCS

Use *corrtype = 'pair-correlation fcs'* to calculate the pair-correlation functions with the central detector element. Suitable for calibration-free FCS measurements on freely diffusing molecules.

<img width="500" height="100" alt="nsparc_paircorr" src="https://github.com/user-attachments/assets/72361796-fb34-401a-a79f-9cd1c37140be" />
<br>
<img width="300" height="100" alt="pda23_paircorr" src="https://github.com/user-attachments/assets/126e4c18-f71b-468d-ac52-7a90adac081a" />
<br>
<img width="400" height="100" alt="airyscan_paircorr" src="https://github.com/user-attachments/assets/c3b506ee-65a2-4d43-8415-8c7c906c3cdd" />

## All cross-correlations with symmetry averaging

Use *corrtype = 'xcorr'* to calculate all cross-correlation functions (CCFs) between (almost) all pairs of detector elements and average over CCFs that correspond to identical spatial shifts between the two elements of the pair. Suitable for checking diffusion anisotropy.

### Nsparc
<img width="600" height="700" alt="nsparc_xcorr" src="https://github.com/user-attachments/assets/73c911c7-8324-47fc-93ba-e0637afce258" />

### PDA-23
<img width="600" height="200" alt="pda23_xcorr" src="https://github.com/user-attachments/assets/d64266f1-0ee0-499d-8829-f637fab7eb05" />

### Airyscan
<img width="600" height="200" alt="airyscan_xcorr" src="https://github.com/user-attachments/assets/64f050a6-2d7d-495a-82b5-096c084014f5" />


## All cross-correlations (without symmetry averaging)

Use *corrtype = 'crossall-ext'* to calculate all CCFs between all pairs of detector elements. Suitable for calibration-free FCS measurements with or without flow.

### Nsparc
<img width="500" height="500" alt="nsparc_xcorrs_png" src="https://github.com/user-attachments/assets/c9aa6ec6-1100-4b39-8eb5-d3009d61cd56" />
<br>
etc. for a total of 25x25 CCFs.

### PDA-23
<img width="500" height="500" alt="pda23_xcorrs" src="https://github.com/user-attachments/assets/0de2b61c-facb-4d50-af2c-d667c9b7c88d" />
<br>
etc. for a total of 23x23 CCFs.

### Airyscan
<img width="500" height="500" alt="airyscan_xcorrs" src="https://github.com/user-attachments/assets/63e82ca1-9d86-4813-9b2f-d72a4b24ba9b" />
<br>
etc. for a total of 32x32 CCFs.

# Summary

The following values for *corrtype* are accepted:

* 'all autocorrelations' or 'fcs': calculate the ACF for each element
* 'spot-variation fcs' or 'svfcs': spot-variation FCS
* 'spot-variation fcs - extended' or 'svfcs-ext': extended version of spot-variation FCS
* 'pair-correlation fcs': CCFs with central element, symmetry averaged
* 'all cross-correlations', 'cross-correlation ffs', 'xcorr', 'xcorrs' or 'crossAll': all CCFs between all elements, symmetry averaged
* 'crossAll-ext': all CCFs between all elements, no averaging applied

The following values for *det* are accepted:

* 'square 5x5' or 'nsparc': for 5x5 square array detector
* 'pda-23', 'luminosa' or 'pda23': for 23 element hexagonal detector, with element numbering from 9 to 31
* 'airyscan' or 'airyscan 32': for 32 elements hexagonal detector