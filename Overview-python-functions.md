# Calculating correlations

## Correlation settings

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
        'square 5x5'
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

## For intensity time-traces

```python
from brighteyes_ffs.fcs.fcs2corr import fcs_load_and_corr_split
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
        in a field with name from "list_of_g_out". THe length of averaging list
        and list_of_g_out must be the same
    list_of_g_out : list of strings, optional
        used for GUI only. The default is None.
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
        in a field with name from "list_of_g_out". THe length of averaging list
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

# Filtering correlation segments

```python
from brighteyes_ffs.fcs.fcs2corr import fcs_av_chunks
```

```python
def fcs_av_chunks(G, listOfChunks):
    """
    Average for each correlation mode the chunks given in listOfChunks.
    Used to calculate the average correlation for the good chunks only.

    Parameters
    ----------
    G : object
        Correlations object that contains all correlations.
    listOfChunks : list
        List with chunk numbers used for the calculation of the average
        e.g. [1, 3, 4, 7].

    Returns
    -------
    G : object
        Same object as input but with the additional fields
        G.det10_F0_averageX
        G.sum3_F0_averageX
        G.sum5_F0_averageX
        G.det10_F1_averageX
        ...
        where the averages are calculated over the listed chunks only.

    """

```