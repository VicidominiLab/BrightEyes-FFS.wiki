# BrightEyes-FFS

BrightEyes-FFS is a toolbox for analysing Fluorescence Correlation Spectroscopy (FCS) and Fluorescence Fluctuation Spectroscopy (FFS) data with array detectors.

The fcs module contains libraries for:

* Calculating autocorrelations and cross-correlations of raw FCS/FFS data (i.e. photon counts vs. time or photon arrival time traces). Supported file types include .h5 (BrightEyes-MCS), .ptu (PicoQuant Luminosa), and .czi (Zeiss Airyscan).
* Fitting correlations to various 2D and 3D diffusion models
* Calibration-free FCS/FFS analysis such as circular-scanning FCS and pair-correlation analysis
* Miscellaneous tools

The fcs_gui module contains libraries for:

* Storing and loading FCS/FFS analysis sessions, as used in the GUI

The pch module contains libraries for:

* Calculating photon counting histograms
* Fitting histograms with Fluorescence Intensity Distribution Analysis (FIDA)

The tools module contains libraries for:

* Fitting various models to data (polynomial, Gaussian, power law, etc.)
* Stokes-Einstein relation
* Save/load 2D arrays to/from .csv files
* Save data to .tiff file
* Miscellaneous tools

----------------------------------

## Installation

You can install `brighteyes-ffs` via [pip] directly from [PyPI]:

    pip install brighteyes-ffs

or using the version on GitHub:

    pip install git+https://github.com/VicidominiLab/BrightEyes-FFS

It requires the following Python packages

    h5py
	joblib
	matplotlib>=3.3.2
	multipletau>=0.3.3
	numpy>=1.19.4
	pandas>=1.1.4
	scipy
	tifffile>=2020.9.29
	seaborn
	imutils
	PyQt5
	qdarkstyle
	nbformat
	ome_types
	czifile
	brighteyes_ism
	notebook
	ptufile

## Getting started 

### Supported file types

The current version of the package can read FFS data in .h5, .tiff, .ptu, and .czi files.

For .h5 files generated with BrightEyes-MCS, no pre-processing is needed. For custom .h5 files, make sure to use the keyword 'data' to store the [Nt x Nc] array of FFS data, with *Nt* the number of time points and *Nc* the number of channels (detector elements). The easiest way to generate correct .h5 files is with the function *brighteyes_ffs.fcs.meas_to_count.numpy2h5*, which takes a 2D numpy array as input. If the data contains photon arrival times, the file must contain datasets called "det0", "det1", etc., with each dataset a 2D array [Np x 2] with *Np* the number of photons, the first column the macrotime in ps, and the second column the microtime in ps.

For .tiff, make sure the data contains one page with a 2D array [Nt x Nc]. Make sure the dwell time in microseconds is stored as a tag called 'dwell_time'.

For .czi files, the data is automatically converted to .h5 upon calculating the correlation. However, the dwell time cannot be automatically read. Instead, make sure a .txt file with the following syntax is stored in the same location as the .czi file. If your file is located at *my_path/my_file.czi*, then add a .txt file with the same name, i.e. *my_path/my_file.txt*, with exactly the following two lines of information:

	DWELL TIME [us]
	42

Replace *42* with your actual dwell time in microseconds. BrightEyes-FFS will automatically generate an .h5 file stored in the same location.

For .ptu files taken with the PicoQuant Luminosa PDA-23 array detector, no pre-processing is needed.

### Calculating correlations

The following arguments are needed:
* *file*: str with path to the data file;
* *accuracy*: int with the number of points for which the correlation is calculated scales with this value. The higher this number, the more points G contains. Note that accuracy does not (always) equal the number of points. Instead, it depends on the algorithm used how many points the final correlation will hvae;
* *split*: float with the duration of a single segment of data for which the correlation is calculated. E.g. for a 100 s time trace, split=20 will result in 5 correlations from a 20 s time trace each;
* *time_trace*: boolean that defines whether or not the time trace should be returned;
* *algorithm*: str with algorithm used to calculate the correlation. Valid options are 'multipletau' (time-based) and 'wiener-khinchin' (fft based). Only needed for intensity traces, not for time-tagged data:
* *list_of_g*: list with the various correlations to be calculated. Acceptable entries are (i) integer numbers for calculating the autocorrelation of a given channel, starting from 0, (ii) a pre-defined string (such as 'central', 'sum3', and 'sum5') or (iii) a custom-made string with the following syntax 'Ca+b+...+cxd+...+e': starting with capital C (for Custom), then a list of channels to sum over (a+b+c), then x, then a second list of channels to sum over. E.g. 'C0+1x2+3' calculates tha cross-correlation between the sum of the channels 0 and 1 and the sum of channels 2 and 3. To calculate the autocorrelation, use simply 'Ca+b+c' (which is equivalent to 'Ca+b+cxa+b+c'). For cross-correlations of single channels, use 'xaabb' with aa and bb the two channel numbers (e.g. 'x0123' for the cross-correlation between channels 1 and 23); (iv) Use *list_of_g=['crossAll']* to calculate all cross-correlations between all pairs of channels;
* *list_of_g_out*: list of str with the same length as *list_of_g* with more readable names of the correlations (optional). E.g., if *list_of_g* contains 'C0+1+2+3+4', then *list_of_g_out* may contain 'sum_first_5ch'. If left emtpy, the names are taken from list_of_g;
* *averaging*: list of str describing which correlations must be averaged (optional). Can only be used when *list_of_g=['crossAll']*. In this case, after all correlations have been calculated, one can choose to calculate and store only averaged correlations and name them with list_of_g_out. Syntax: '**a**x**b**+**c**x**d**+**e**x**f**', with axb the CCF of detector element a and b. E.g. to only keep two correlations, one being the average of CCF 1x2 and CCF 3x4, and the second one being the average of CCF 5x6, 7x8, and 9x10, use *averaging = ['1x2+3x4', '5x6+7x8+9x10']* and *list_of_g_out=['first_xcorr', 'second_xcorr']*

The variables list_of_g, list_of_g_out, and averaging can be automatically retrieved for the most common FFS analyses, using

```python
from brighteyes_ffs.fcs.corr_input_from_kw import get_corr_input
list_of_g, list_of_g_out, averaging = get_corr_input(corrtype='all cross-correlations', det='pda-23')
```

The options for *corrtype* are: 'all autocorrelations', 'spot-variation fcs', 'spot-variation fcs - extended', 'pair-correlation fcs', or 'all cross-correlations'. The options for *det* are 'square 5x5', 'pda-23', or 'airyscan 32'.

If your data contains time-traces, use the following code to calculate correlations:

```python
from brighteyes_ffs.fcs.fcs2corr import fcs_load_and_corr_split as correlate
list_of_g = ['central', 'sum3', 'sum5', 'x1112', 'C1+3+7', 'C4+5+6x7+8+9']
G, time_trace = correlate(file, list_of_g=list_of_g, accuracy=16, split=10, time_trace=True, algorithm='multipletau')
```

If your data contains time-tagged photons, use instead the following code:

```python
from brighteyes_ffs.fcs.atimes2corrparallel import atimes_file_2_corr as correlate
list_of_g = ['central', 'sum3', 'sum5', 'x1112', 'C1+3+7', 'C4+5+6x7+8+9']
G, time_trace = correlate(file, list_of_g=list_of_g, accuracy=16, split=10, time_trace=True)
```

G is an object with 2D arrays (tau, G) for each correlation in list_of_g an attribute, e.g. G.central contains the autocorrelations for the central detector element. In particular *G.central.chunks* contains a 3D array [Nchunks x Ntau x 2] with the first dimension the chunk number, and for each chunk a 2D array with tau in the first column and G in the second column. To calculate the average over all chunks, use *G.central.average()*, which returns *G.central.average() = [tau, mean(G), std dev(G)]*. 

### Removing artifacts

Correlation curves from different segments can be ordered from best (least deviation from the average) to worst (most deviation from the average). The worst curves, e.g. caused by bright aggregates entering the focal volume, can be removed from the analysis:

```python
from brighteyes_ffs.fcs.filter_g import good_chunks_from_g_obj as good_chunks_idx
idx = good_chunks_idx(G, filt='sum5', f_acc=0.66) # look at the sum5 and accept 66 percent
G.good_chunks = idx # store good chunks in the Correlations object
G.central.average(G.good_chunks) # return the average over good chunks only
```
	
Here, good_chunks_idx is a function that checks all sum5 ACFs and returns the indices of the 7 (0.66*10 segments) best curves. Then, G.average_chunks(idx) calculates a 'custom' average of the good chunks only, stored in attributes such as *G.sum5_averageX*. Note that the same indices are used for all correlations, so *G.central_averageX*, *G.sum3_averageX*, etc. will contain the respective average over the same indices.

### Fitting correlations

The library *fcs_fit* contains several fit functions. It requires the following input parameters:

* *fitfun*: str describing the fit function: 'fitfun_2c' (for 1 or 2-component free diffusion), 'fitfun_an' (for 1-component anomalous diffusion), 'fitfun_dualfocus' (for free diffusion with two focii displaced from each other), 'fitfun_circfcs' (for free diffusion with a circularly scanning excitation beam), 'mem_fit_free_diffusion' (for free diffusion with a large number of components), 'fitfun_free_diffusion_2d' (for 1 or 2-component free diffusion in 2D), or 'fcs_analytical_2c_anomalous' (for 2-component anomalous diffusion). Instead of a string, *fitfun* can also be the function itself, so any function can be given as input. The function must take as input parameters the lag times, the fit parameters and the experimental ACF and return the residuals:
* *fit_info*: 1D boolean array containing 0s and 1s for parameters that have to be kept fixed and fitted, respectively:
* *param*: 1D float array containing the starting values for all parameters. If multiple ACFs are fitted simultaneously, *param* is a 2D array [param, curve].
* *global_param*: 1D boolean array containing containing 0s and 1s for parameters that can be different or must be the same across different ACFs, respectively. Only needed when multiple curves are fitted simultaneously.

Example of fitting individual curves, e.g. as done in spot-variation FCS:

```python
sstart_idx = 2 # start index of the fit
stop_idx = 141 # stop index

fitfun = 'fitfun_2c'
fit_info = np.asarray([1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0]) # fit N and tauD (we fit with one component)
lBounds  = np.asarray([1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1])*(-1e6) # lower bounds for all parameters
uBounds  = np.asarray([1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1])*(1e6) # upper bounds for all parameters
param    = np.asarray([1.0, 1, 1, 1, 0, 0, 1, 5, 0, 0, 0]) # starting values for all parameters

Gall, tau, Gstd = G.get_av_corrs(G.list_of_g_out, av='_averageX')
Gall = Gall[start_idx:stop_idx,:]
tau = tau[start_idx:stop_idx]

fitresults = []
for i in range(len(list_of_g)):
    fitresult = fcs_fit(Gall[:, i], tau, fitfun, fit_info, param, lBounds, uBounds, plotInfo=-1)
    fitresults.append(fitresult)

# print fit result
for i, corr in enumerate(list_of_g):
    fitresult = fitresults[i]
    print(corr)
    print(f"N = {fitresult.x[0]:.2f}")
    print(f"tau_D = {fitresult.x[1]:.2f} ms\n")
```

Fitresult.x contains all output parameters (both fitted and fixed) and fitresult.fun the residuals.

To fit multiple curves simultaneously, as done in cross-correlation FFS, use:

```python
from brighteyes_ffs.fcs.fcs_fit import fcs_fit_dualfocus as my_fit_fun
# order of parameters:     N      D      w0     SF     rhox   rhoy   vx     vy     offset
fit_info     = np.asarray([True,  True,  True,  False, False, False, False, False, False]) # should the parameter be fitted?
global_param = np.asarray([True,  True,  False, False, False, False, True,  True,  False]) # should the parameter be the same for every curve?
lbounds      = np.asarray([1e-12, 1e-12, 1e-12, 1e-12, 1e-12, 1e-12, 1e-12, 1e-12, 1e-12]) # lower bounds in case of fit
ubounds      = np.asarray([1e12,  1e12,  1e12,  1e12,  1e12,  1e12,  1e12,  1e12,  1e12])  # upper bounds in case of fit

rho_all = [72.0, 144.0, 72.0, 144.0, 72.0, 144.0, 72.0, 144.0, 72.0, 144.0, 72.0, 144.0] # distance between focal volumes (nm)
start_idx = 350 # start index for the fit
stop_idx = 700 # stop index for the fit

# Make a 2D array (Np x Nc) with Np the number of parameters and Nc the number of curves that need to be fitted simultaneously
param = np.zeros((len(fit_info), len(list_of_g_out)))
for i, corr in enumerate(list_of_g_out):
    param[:, i] = np.asarray([1, 50, 200, 5.0, rho_all[i], 0, 0, 0, 0]) # starting values

# Get all average correlations
G_all, tau, G_std = G.get_av_corrs(list_of_g_out)

# Perform fit
fitresult = fcs_fit(G_all[start_idx:stop_idx,:], tau[start_idx:stop_idx], my_fit_fun, fit_info, param,
                   lbounds, ubounds, plotInfo=-1, global_param=global_param)

print('All 9 values for all 12 curves:')
print_table(fitresult.x)
```

The variable *fitresults* contains a list of *N* elements, with *N* = len(list_of_g), in which each element is the output of a scipy.optimize.least_squares call. E.g. fitresults[0].fun contains the residuals for the first fit (typically the detector central element in spot-variation FCS). Similarly, fitresults[0].x contains the fitted parameter values.

### Checking the diffusion law

In spot-variation FCS, the diffusion law tau_D vs w0^2 is plotted and fitted with a linear curve to derive the diffusion modality. Here, tau_D is the diffusion time and w0^2 the beam waist squared for each of the three curves, as found in a calibration measurement. For free diffusion, the fit must go through the origin. A positive intercept with the y-axis means anomalous diffusion caused by microdomain formation, a negative intercept anomalous diffusion caused by a meshwork. To check the diffusion law, use:

```python
taufit = np.asarray([fitresults[i].x[0] for i in range(3)]) # diffusion times in ms for the three curves
w0 = np.asarray([220, 290, 364])*1e-3 # beam waists from calibration in micrometer
fitresult = fit_curve(taufit, w0**2, 'linear', [1, 1], param=[1, 1], lBounds=[-1e6, -1e6], uBounds=[1e6, 1e6], savefig=0) # use 'linear' for y = a*x + b, param = starting values
```

Plotting the diffusion law:

```python
taufitres = np.zeros(len(w0) + 1)
taufitres[0] = fitresult.x[1]
taufitres[1:] = taufit - fitresult.fun

w02fit = np.zeros(len(w0) + 1)
w02fit[1:] = w0**2

plt.figure()
plt.scatter(w0**2, taufit)
plt.plot(w02fit, taufitres)
```

### GUI

To get familiar with the BrightEyes-FFS package, we highly recommend using the GUI (https://github.com/VicidominiLab/BrightEyes-FFS-GUI) which contains an automatic Jupyter Notebook writing tool.

## License

Distributed under the terms of the [GNU GPL v3.0] license,
"BrightEyes-FFS" is free and open source software

## Contributing

You want to contribute? Great!
Contributing works best if you creat a pull request with your changes.

1. Fork the project.
2. Create a branch for your feature: `git checkout -b my-new-feature`
3. Commit your changes: `git commit -am 'My new feature'`
4. Push to the branch: `git push origin my-new-feature`
5. Submit a pull request!