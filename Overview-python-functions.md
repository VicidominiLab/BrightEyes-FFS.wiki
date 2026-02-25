# Calculating correlations

## Correlation settings

### Find correlations to calculate using keywords

```python
from brighteyes_ffs.fcs.corr_input_from_kw import get_corr_input
```

```python
def get_corr_input(corrtype, det):
    """
    Make input for correlation calculation by using predefined keywords.
    The output of this function can be used in atimes_file_2_corr()
    which takes list_of_g, list_of_g_out, and averaging as input parameters

    In other words, the function atimes_file_2_corr needs several input
    parameters describing which correlations to calculate, over which to
    average, and what their output names should be. Instead of manually entering
    these parameters, you can use this function, which contains the most used
    correlation and detector types.

    Parameters
    ----------
    corrtype : str
        Describe which correlation to calculate. Either
        'all autocorrelations'
        'spot-variation fcs'
        'spot-variation fcs - extended'
        'pair-correlation fcs'
        'all cross-correlations'
        
    det : str
        Describe which detector is used. Either
        'square 5x5' or '5x5'
        'pda-23'
        'airyscan 32'
        
    Returns
    -------
    list_of_g : list of str
        Describes all correlations that need to be calculated.
    list_of_g_out : list of str
        Gives user-friendly names to these correlations.
    averaging : list of str
        Describes which correlations need to be averaged.

    """
```

```python
# Example
list_of_g, list_of_g_out, averaging = get_corr_input('spot-variation fcs', '5x5')
```

### Visual scheme of the correlations that will be calculated

```python
from brighteyes_ffs.fcs.plot_corrs_scheme import plot_correlations_microimage
```

```python
def plot_correlations_microimage(detector, list_of_g, list_of_g_out=None, averaging=None, figsize=(5,5), savefig=None):
    """
    Plot scheme of the detector with correlations indicated as colored pixels
    or arrows.
    Uses output from get_corr_input, e.g.
    list_of_g, list_of_g_out, averaging = get_corr_input('pair-correlation fcs', 'airyscan')
    plot_correlations_microimage('airyscan', list_of_g, list_of_g_out, averaging)

    Parameters
    ----------
    detector : str
        Detector, either '5x5', 'pda-23', 'airyscan'..
    list_of_g : list
        List of the correlations that are calculated.
    list_of_g_out : list of str, optional
        Names of the correlations. The default is None.
    averaging : list, optional
        List of which correlations are averaged. The default is None.
    figsize : tuple, optional
        Figure size. The default is (5,5).
    savefig : str
        Path to the figure to save. If None, don't save the figure. Default None.

    Returns
    -------
    Plot.

    """
```

```python
# Example
from brighteyes_ffs.fcs.corr_input_from_kw import get_corr_input
from brighteyes_ffs.fcs.plot_corrs_scheme import plot_correlations_microimage
det = 'pda-23'
list_of_g, list_of_g_out, averaging = get_corr_input('spot-variation fcs', det)
plot_correlations_microimage(det, list_of_g, list_of_g_out, averaging, figsize=(5,5), savefig=None)
```

## For intensity time-traces

```python
from brighteyes_ffs.fcs.fcs2corr import fcs_load_and_corr_split as correlate
```

```python
def fcs_load_and_corr_split(fname,
    list_of_g=['central', 'sum3', 'sum5'],
    accuracy=16,
    split=10,
    binsize=1,
    time_trace=False,
    metadata=None,
    root=0,
    list_of_g_out=None,
    averaging=None,
    algorithm='multipletau'):
    """
    Load data from a file in chunks and calculate correlations.

    Parameters
    ----------
    fname : string
        File name.
    list_of_g : list, optional
        List of correlations to be calculated.
        The default is ['central', 'sum3', 'sum5'].
    accuracy : int, optional
        Accuracy of the autocorrelation function. The default is 16.
    split : float, optional
        Number of traces to split the data into
        E.g. split=10 will divide a 60 second stream in 10 six second
        traces and calculate G for each individual trace. The default is 10.
    binsize : int, optional
        Bin the data in bins of size binsize, only used for pch analysis
    time_trace : boolean, optional
        see output. The default is False.
    metadata : None or object, optional
        if None: metadata is extracted from .txt info file
        if metadata Object: meta is given as input parameter. The default is None.
    root : int, optional
        used for GUI only to pass progress. The default is 0.
    averaging : list of strings
        used to average cross correlations, e.g.
        averaging = ['14x12+15x3', '10x12+9x3', '12x14+3x15']
        averages the xcorr between ch14x12 and ch15x13 and saves them
        in a field with name from "list_of_g_out". The length of averaging list
        and list_of_g_out must be the same
    list_of_g_out : list of strings, optional
        output names of the correlations. Default is None, taking the same names
        as list_of_g
    algorithm : string
        Which algorithm to use for calculating G:
            "multipletau": calculate G in time domain
            "wiener-khinchin": calculate G using fft

    Returns
    -------
    G : object
        Object with all autocorrelations
        E.g. G.central contains the array with the central detector
        element autocorrelation.
    data : np.array()
        if time_trace == False: last chunk of raw data
        if time_trace == True: full time trace binned: [Nx25] array.

    """
```

```python
from brighteyes_ffs.fcs.fcs2corr import fcs_load_and_corr_split as correlate

file = r'Y:\Data MMS server\FCS_Setup\NIsystem\2025\2025-04-30_beads\01_20nmbeads_488_LP57_y_100_x_100.bin'
list_of_g = ['central', 'sum3', 'sum5']
algorithm = 'multipletau' #'multipletau' for time-domain calculation, 'wiener-khinchin' for fft based calculation
accuracy = 20 # the higher this number, the more points the correlation will have
chunksize = 5 # split the data in segments of this length (in seconds) and calculate the ACF for each segment separately
time_trace = True # return also the intensity time trace

G, time_trace = correlate(file, list_of_g=list_of_g, algorithm=algorithm, accuracy=accuracy, split=chunksize, time_trace=time_trace)
```

## For photon time-tagging data

```python
from brighteyes_ffs.fcs.atimes2corrparallel import atimes_file_2_corr
```

```python
def atimes_file_2_corr(fname,
    list_of_g=['central', 'sum3', 'sum5'],
    accuracy=16,
    split=10,
    time_trace=False,
    root=0,
    list_of_g_out=None,
    averaging=None):
    """
    Calculate correlations between several photon streams with arrival times
    stored in an h5 or ptu TCSPC file

    Parameters
    ----------
    fname : str
        Path to the file
    list_of_g : list
        List of correlations to calculate
        e.g. [4, 12, 'sum3', 'sum5', 'x1011'] or ['crossAll']
    accuracy : float, optional
        Accuracy with which to calculate G. The default is 50.
    root : int, optional
        used for GUI only to pass progress. The default is 0.
    averaging : list of strings
        used to average cross correlations, e.g.
        averaging = ['14x12+15x3', '10x12+9x3', '12x14+3x15']
        averages the xcorr between ch14x12 and ch15x13 and saves them
        in a field with name from "list_of_g_out". The length of averaging list
        and list_of_g_out must be the same
    split : float, optional
        Chunks size (s) with which to split the data. The default is 10.
    time_trace : boolean
        If true, return also the time trace
    list_of_g_out : list of strings, optional
        Names of the correlation curves. The default is None.

    Returns
    -------
    G : object
        object with [N x 2] matrices with tau and G values
    data : np.array(1000 x Nc)
        2D array with the photon time traces for each channel
        The full time trace is compressed into 1000 points per channel

    """
```

```python
# Example
from brighteyes_ffs.fcs.corr_input_from_kw import get_corr_input
from brighteyes_ffs.fcs.atimes2corrparallel import atimes_file_2_corr as correlate_file

file = r'DNA_40bp_Alexa488.ptu'
accuracy = 20 # the higher this number, the more points the correlation will have
split = 1 # split the data in segments of this length (in seconds) and calculate the ACF for each segment separately
return_time_trace = True # return the intensity time trace
list_of_g, list_of_g_out, averaging = get_corr_input(corrtype='spot-variation fcs', det='pda-23')
G, time_trace = correlate_file(file,
                               list_of_g=list_of_g,
                               accuracy=accuracy,
                               split=split,
                               time_trace=return_time_trace,
                               list_of_g_out=list_of_g_out,
                               averaging=averaging)
```

# Filtering correlation segments

All correlations of a certain type (e.g. 'sum 5x5') of a single measurement are sorted from best chunk to worst chunk, based on how much the correlation of each chunk deviates from the average. The indices of the 'good' segments, defined as the best xx percent, are returned.

```python
def good_chunks_from_g_obj(G, filt='sum5', f_acc=0.66):
    """
    Check for bad chunks in autocorrelations object

    Parameters
    ----------
    G : Correlations object
        Object with fields for correlation curves, e.g. G.sum5_chunk0.
    filt : str, optional
        Choose which correlation type to use for filtering. The default is 'sum5'.
    f_acc : float, optional
        Acceptance ratio. The default is 0.66, meaning that the 1/3 worst
        correlation curves are rejected. Quality is defined as how close to the
        mean a curve is

    Returns
    -------
    idx : list
        List with the indices of the good chunks

    """
```

The function makes use of:

```python
def sort_g_array(G, optimize=True):
    """
    Automated suppression of artifacts in FCS data
    based on the article by Ries et al., Opt. Express, 2010.
    
    Parameters:
    G : np.ndarray
        2D array (m x n) with each column containing an autocorrelation curve
        (m lag time points, n curves).
        
    Returns:
    indsorted : np.ndarray
        List of the indices from best to worst correlation.
    Gsorted : np.ndarray
        Sorted autocorrelation array from low to high deviation.
    dGmArray : np.ndarray
        Sorted autocorrelation deviations from low to high.
    
    """
```

Average the correlations of the good chunks only to get the final correlation used for fitting:

```python
G.average_chunks(list_of_chunks)

    """
    Average for each correlation mode the chunks given in listOfChunks.
    Used to calculate the average correlation for the good chunks only.
    In-place method of the Correlations class.

    Parameters
    ----------
    G : object
        Correlations object that contains all correlations.
    list_of_chunks: list
        List with chunk numbers used for the calculation of the average
        e.g. [1, 3, 4, 7].

    The following fields are added to G:
        G.det10_averageX
        G.sum3_averageX
        G.sum5_averageX
        ...
        where the averages are calculated over the listed chunks only.
    """
```

```python
# Example
from brighteyes_ffs.fcs.filter_g import good_chunks_from_g_obj as good_chunks_idx
idx = good_chunks_idx(G, filt='sum5', f_acc=0.66) # look at the sum5 and accept 66 percent
G.average_chunks(idx) # average good chunks
```

# Plotting correlations

```python
from brighteyes_ffs.fcs.plots import plot_corrs_av, plot_corrs
```

```python
def plot_corrs_av(G, av='_averageX', fig=None, ax=None, figsize=None, cmap='tab20c', return_fig=False):
    """
    Plot average correlations

    Parameters
    ----------
    G : Correlations object
        Correlations object from fcs2corr .
    av : str
        Use '_average' for average over all segments or
        '_averageX' for average over good chunks only (the latter
        works only when the average over a custom set of chunks
        has been calculated using
        G.average_chunks(my_list_of_good_chunks)
    fig : plt.figure(), optional
        Figure. If none, open new figure. The default is None.
    ax : axis, optional
        Axis. If None, open new figure. The default is None.
    figsize : tuple, optional
        Size of the figure. The default is (4,2).
    cmap : str, optional
        Color map. The default is 'viridis'.
    return_fig : boolean, optional
        Return the figure and axis handle or not? Default is false.

    Returns
    -------
    fig, ax. : figure and axis
        If False, nothing is returned.

    """
```

```python
def plot_corrs(G, idx=None, fig=None, ax=None, figsize=None, cmap='viridis', return_fig=False):
    """
    Plot correlations

    Parameters
    ----------
    G : Correlations object
        Correlations object from fcs2corr .
    idx : list
        List of good segments
    fig : plt.figure(), optional
        Figure. If none, open new figure. The default is None.
    ax : axis, optional
        Axis. If None, open new figure. The default is None.
    figsize : tuple, optional
        Size of the figure. The default is (4,2).
    cmap : str, optional
        Color map. The default is 'viridis'.
    return_fig : boolean, optional
        Return the figure and axis handle or not? Default is false.

    Returns
    -------
    fig, ax. : figure and axis
        If False, nothing is returned.
    """
```

```python
# Example
# Calculate G using
# G, time_trace = correlate(file, ...)
from brighteyes_ffs.fcs.plots import plot_corrs_av
plot_corrs_av(G, av='_average') # plot average over all chunks
```

# Fitting correlations

```python
def fcs_fit(Gexp, tau, fitfun, fit_info, param, lBounds, uBounds, plotInfo, savefig=0, plotTau=True, weights=1, global_param=None):
    """
    Fit experimental fcs data to the analytical model
    Assuming 3D diffusion in a Gaussian focal volume
    No triplet state assumed

    Parameters
    ----------
    Gexp : 1D numpy array
        Vector with experimental autocorrelation curve (G).
    tau : 1D numpy array
        Vector with lag times [s].
    fitfun : string or function
        Fit function (either string or the actual function)
        'fitfun_2c'           Fit two components
        'fitfun_dualfocus'    Fit two-focus fcs
        'fitfun_circfcs'      Circular scanning-fcs.
        'fitfun_free_diffusion_2d'
        'fcs_analytical_2c_anomalous'
    fit_info : 1D numpy array
        np.array boolean vector with [N, tauD, SP, offset, 1e6*A, B, vx, vy,...]
        1 if this value has to be fitted
        0 if this value is fixed during the fit.
    param : 1D numpy array
        np.array vector with start values for [N, tauD, SP, offset, A, B, vx, vy]
        A ~ 1e6*2.5e-8
        B ~ -1.05.
    lBounds : 1D numpy array
        Lower bounds for ALL parameters.
    uBounds : 1D numpy array
        Upper bounds for ALL parameters.
    plotInfo : string
        "central", "sum3", or "sum5". Determines only the color of the plot
        -1 to not plot the figure.
    savefig : scalar or string, optional
        0 to not plot but not save the figure
        file name with extension to save as "png" or "eps". The default is 0.
    plotTau : boolean, optional
        Plot option. The default is True.
    weights : int or 1D np.array(), optional
        Weights for the fit. The default is 1.

    Returns
    -------
    fitresult : object
        Output of least_squares
        fitresult.x: parameter results (both fitted and fixed)
            tauD in [ms].
        fitresult.fun: residuals

    """
```

# Fitting the diffusion law

```python
def fit_curve(y, x, fitfun, fitInfo, param, lBounds, uBounds, savefig=0):
    """
    Fit 1D curve with a power law y = A * B^x + C or other function

    Parameters
    ----------
    y : np.array()
        Vector with y values.
    x : np.array()
        Vector with x values.
    fitfun : str
        Fit function
        'powerlaw'           A * B^x + C
        'exp'                A * exp(-alpha * x) + B
        'linear'             A * x + B.
    fitInfo : np.array()
        np.array boolean vector with [A, B, C]
        1 if this value has to be fitted
        0 if this value is fixed during the fit.
    param : np.array()
        np.array vector with start values for [A, B, C]
        A ~ 1e6*2.5e-8
        B ~ -1.05.
    lBounds : np.array()
        Vector with lower bounds for the parameters.
    uBounds : np.array()
        Vector with upper bounds for the parameters.
    savefig : boolean or str, optional
        0 to not save the figure
        file name with extension to save as "png" or "eps".
        The default is 0.

    Returns
    -------
    fitresult : object
        Output of least_squares
        fitresult.x = fit results.

    """
```