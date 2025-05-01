----UNDER CONSTRUCTION----

# Introduction

The PAMGuard deep learning module is able to import most Tensorflow, PyTorch or ONNX models. However, for PAMGuard to be able to use these models for species classification it needs to know what particular type of input a model requires and how to convert sounds or detections into that input. These inputs and subsequent outputs can be different for each model and so PAMGuard requires an additional snippet of metadata attached to every model to be able to successfully import and use different deep learning classifiers.


# Deep learning metadata 

PAMGuard has multiple ways to import models, however, they all require this metadata which is always provided in a JSON format, usually from a small file zipped up with each model. The JSON file tells PAMGuard what type of deep learning model is being imported, what the raw data input is, how to convert that input into the required input for the model and then what the output is. The following is a step by step guide of the JSON format.

# Deep learning JSON format - the basics

We will use the following JSON file as an example to work on

## Describing the model

## Data Transforms

### PREEMPHSIS pre_emph

Basic filter which reduces lower frequencies.
<p>
Parameters
<p>
`factor` the pre-emphasis factor between 0 and 1 which defines the degree of filtering.

Example
```
JSON

```

## DECIMATE_SCIPY (decimate_scipy)

Decimates the signal to a high or lower amplitude including anti-aliasing
filters. Note this uses a method of decimation similar to scipy which is widely used in Python.
<p>
Parameters

Example

## DECIMATE

Decimates the signal to a high or lower amplitude including anti-aliasing
filters.
<p>
One associated parameter- the sample-rate in samples per second to decimate
or interpolate to.

## TRIM

Trims the acoustic data to new length.
<p>
Two associated parameters- the start and end sample to keep

## PEAK_TRIM

Trims the acoustic data to new length around the peak of the waveform
<p>
Two associated parameters- padding and peak search type. Padding is the
number of samples to trim to. So for example 128 samples keeps 64 samples
before the peak and 64 samples after. The second parameter is an int flag for
the type of peak search. Peak search types are 1 - max peak - select the max
value in the waveform as a peak.

## NORMALISE_WAV

Normalises the waveform to zero mean and standard deviation of 1.
<p>
Three associated parameters - the target mean and std for the nomralization e.g. 0 and 1 are often used.
Parameter 3 is an integer which defines which type of normalisation to use.
KETOSNORM is the ketos method.
PGNORM is the PAMGuard method.
MEANNORM is a standard subtract the mean and divide by absolute value.

## FILTER

Filter a waveform.
<p>
Five associated parameters
* Filter type (int) - low pass = 0, high pass = 1, band pass = 2
* Filter order(int) - the filter order.
* Filter method (int) - Butterworth = 0, Chebyshev = 1
* Low cut frequency - ignored when using low pass
* High cut frequency - ignored when using high pass

## SPECTROGRAM

Converts a waveform to a spectrogram
<p>
Two associated parameters - the FFT length and FFT hop size in samples. The
hop is the number of samples from the start of the last FFT window to move.

## SPECTROGRAMKETOS

Converts a waveform to a spectrogram in exactly the same as the Ketos library
<p>
Two associated parameters - the FFT length and FFT hop size in samples. The
hop is the number of samples from the start of the last FFT window to move.
The third parameter is window size which is in seconds.

## SPECCROPINTERP

Crops a spectrogram image between two frequency values and interpolates the
image to be a specified pixel size.
<p>
Three associated parameters;
* Minimum frequency in Hz
* Maximum frequency in Hz
* The number of bins between to the minimum and maximum frequency. Integer
number

## SPECNORMALISE

Normalises the spectrogram

## SPECNORMALISE_MINIMAX

Normalises the spectrogram using a min max normalisation.
<p> No associated paramters.

## SPECNORMALISEROWSUM

Normalises the spectrogram by summing squared rows and dividing by the square
root of the sum. There are no associated parameters.

## SPEC2DB

Converts a spectrogram from linear to log10 units. No associated parameters.

## SPECCLAMP

Clamps the spectrogram between two values. Only values between the clamp
values are kept. Values outside the clamp values are set to the minimum and
maximum of the clamp depending on whether they are above the maximum or below
the minimum clamp values respectively.
<p>
Two associated parameters - the minimum and maximum clamp values.

## SPECNORMALISESTD

Normalize the data array to specified mean and standard deviation.

For the data array to be normalizable, it must have non-zero standard
deviation. If this is not the case, the array is unchanged by calling this
method.
<p>
Two associated parameters - the mean and std of the normalized array.
Defaults are 0 and 1 respecetively
@param mean - Mean value of the normalized array. The default is 0.
@param std  - Standard deviation of the normalized array. The default is 1.
@return the normalised array

## REDUCETONALNOISE_MEDIAN

Subtracts from each row the median value of that row.
<p>
No associated parameters.

## REDUCETONALNOISE_MEAN

Reduce continuous tonal noise produced by e.g. ships and slowly varying
background noise by subtracting from each row a running mean, computed
according to the formula given in Baumgartner & Mussoline, Journal of the
Acoustical Society of America 129, 2889 (2011); doi: 10.1121/1.3562166
<p>
One associated parameter - timeConstLen - Time constant in number of samples,
used for the computation