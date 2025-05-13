----UNDER CONSTRUCTION----

# Introduction

The PAMGuard deep learning module is able to import most Tensorflow, PyTorch or ONNX models. However, for PAMGuard to be able to use these models for species classification it needs to know what particular type of input a model requires and how to convert sounds or detections into that input. These inputs and subsequent outputs can be different for each model and so PAMGuard requires an additional snippet of metadata attached to every model to be able to successfully import and use different deep learning classifiers.


# Deep learning metadata 

PAMGuard has multiple ways to import deep learning models, however, they all require associated metadata provided in a JSON format, usually from a small file zipped up with each model. The JSON string tells PAMGuard what type of deep learning model is being imported, what the raw data input is, how to convert that input into the required input for the model and then what the output is. The following is a step by step guide on the JSON format used.

# PAMGuard's deep learning JSON schema - the basics

We will use the following example JSON file which is used to implement a North Atlantic right whale up-call network by Shiu and Palmer et al. 2019. The right whale model was developed using TensorFlow accepts a normalised spectrgram image of a specific size as an input returning a binary result as to whether the spectrogram contains a right whale up call or not. The entire JSON metadata required is as follows.

```json
{
 "framework_info": {"framework": "Bespoke"},
 "model_info": {
  "output_shape": [
   -1,
   2
  ],
  "input_shape": [
   -1,
   40,
   40,
   1
  ]
 },
 "class_info": {
  "name_class": [
   "Noise",
   "Right Whale"
  ],
  "num_class": 2
 },
 "transforms": [
  {
   "name": "load_audio",
   "params": {"sr": 2000}
  },
  {
   "name": "spectrogram",
   "params": {
    "fft": 256,
    "hop": 100
   }
  },
  {
   "name": "freq_compression",
   "params": {
    "bins": 40,
    "fmin": 47,
    "fmax": 357
   }
  },
  {
   "name": "norm_row_sum",
   "params": {}
  }
 ],
 "description": "Metadata for acoustic deep learning",
 "version_info": {"version": 1},
 "seg_size": {"size_ms": 2000}
}
```

This is saved as a `.pdtf` file which can be zipped up with the Tensorflow model and imported directly into PAMGuard. We will use this example as reference to briefly describe the different fields required with the next section describing each field and all possible parameters in detail

## Describing the right whale model
The JSON data contains multiple fields. We will take each of these in turn and describe how it contributes toimporting the right whale model into PAMGuard.

`framework_info` describes the broad framework that PAMGuard will use to import the model. `bespoke` indicates that the model does not belong to a known deep learning framework e.g. Koogu, Keras, AnimalSpot or DelphinID.

`model_info` describes the expected shape of the input and output data. Here the `input_shape` is [-1, 40, 40, 1] means we expect a 40x40 pixel image with one colour value. The -1 means that we can send a stack of images to the models. `output_shape` of [-1,2] means that for each image we expect two results; in this case the first value is the probability of the image being a right whale up-call and the second value is the probability of the image being noise.

`class_info` tells PAMGuard how to interpret the output data. Usually this means naming the output results, in this case "Noise" and "Right Whale" show that the first output result tells us the probability that the deep learning model things the image is noise and second results the probability that the image is an up-call.

`transforms` is by far the most complex field in the JSON scheme. It consists of a list of transforms that sequentially transform the input data to a format required by PAMGuard to run a deep learning model. In the majority of cases the input data is a snippet of raw audio data. however, inputs can be detections or groups of detections depending on the defined framework. Here there are 4 transforms which convert a raw audio snippet 2000 ms long (see `seg_size`) into a 40x40 image for the deep learning model.
* `load_audio` decimates or up samples the audio data depending on `sr` which is the sample rate in samples per second
* `spectrogram` converts the raw audio from `load_audio` into a spectrogram with an FFT length of 256 samples (`fft`) and an FFT hop of 100 samples (`hop`). 
* `freq_compression` take the 2D data from `spectrogram`, crops the data between `fmin` and `fmax` in Hz and then interpolates the y-axis data so that it is 40 `b`ins` in size. 
* `norm_row_sum` performs a row normalisation on the cropped image from `freq_compression`. This transform has no associated paramaters. 

`description` is simply a human readable description so a user understands what these metadata are for. It is not used in PAMGuard.

`version_info` indicates the version of the metadata standard used. Currently this is 1.

`seg_size` defines the segment size. In general the deep learning classifer works by segmenting raw sound data. Tne segment_size is the size of raw data required by the model in milliseconds. Here the right whale model always requires 2000 ms ofd raw audio to convert to an image.

# PAMGuard's deep learning JSON schema
The above example provides a basic idea of the JSON scheme. The point of this methodology is to make a flexible system to allow PAMGuard to run multiple types of deep learning model. This means there are many options of to the schema, especially for `transforms`. The following is the complete documentation of the JSON schema for PAMGuard, describing each field required and associated parameters.

## General


## Transforms

### Framework information (framework_info)

Identifies the framework that PAMGuard will use to run the deep learning model. Current frameworks are:

- Bespoke - a Tensorflow or PyTorch model trained using bespoke code
- ketos - models trained in the [Ketos library]()
- animalspot - models trained in the [animalspot library]()
- koogu - models trained in the [koogu library]()
- delphinid - [delphinID]() models.
- deepacoustics - [deepAcoustics]() models.


_Example_

```json
 "framework_info": {"framework": "Bespoke"},
```

### PREEMPHSIS (pre_emph)

Basic filter which reduces lower frequencies.

_Parameters_

`factor` the pre-emphasis factor between 0 and 1 which defines the degree of filtering.

_Example_

```json
 {
  "name": "pre_emph",
  "params": {"pre_empf_factor": 0.98}
 }
```

### DECIMATE_SCIPY (decimate_scipy)

Decimates the signal to a high or lower amplitude including anti-aliasing
filters. Note this uses a method of decimation similar to scipy which is widely used in Python.

_Parameters_

`sr` - the samples in samples per second to decimate or up-sample to. 

_Example_

```json
{
  "name": "load_audio_scipy",
  "params": {"sr": 48000}
 }
```

### DECIMATE (load_audio)

Decimates the signal to a high or lower amplitude including anti-aliasing
filters - this method of decimating is simialr to PAMGuard's decimator. 


_Parameters_

`sr` - the samples in samples per second to decimate or up-sample to. 

_Example_

```json
{
  "name": "load_audio",
  "params": {"sr": 48000}
 }
```

### TRIM (trim)

Trims the acoustic data to new length.

_Parameters_

`min` - the start sample counting from 0 to trim from. 

`max` - the start sample counting from 0 to trim to

_Example_

```json
 {
  "name": "trim",
  "params": {
   "min": 0,
   "max": 2048
  }
```

### PEAK_TRIM (peak_trim)

Trims the acoustic data to new length around the peak of the waveform

_Parameters_

`pad`  the number of samples to trim to. So for example 128 samples keeps 64 samples
before the peak and 64 samples after. 

`peak_method`  an int flag for the type of peak search. Peak search types are 0 - max peak - select the max
value in the waveform as a peak. More methods may be implemented in future releases

_Example_

```json
{
  "name": "peak_trim",
  "params": {
   "pad": 128,
   "peak_method": 0
  }
 }
```

### NORMALISE_WAV (normalize_wav)

Normalises the waveform using various different methods of normalisation. 

<p>
Three associated parameters - the target mean and standard deviation for the nomralization e.g. 0 and 1 are often used.

_Parameters_

```mean``` the target mean assumng a full scale range between -1 and 1.

```std``` the targer standa deviation assuming a full scale range between -1 and 1. 

```type``` the type of normalisaton to use. 

* PGNORM - 0 - standard PAMGuard method
* KETOSNORM - 1 - subtract the mean and then divide by the target mean and multiply target standard deviation. Used by the Ketos library. 
* MEANNORM - 2 - is a standard subtract the mean and divide by absolute value.
* ZSCORE - 3 - Transform  waveform data such that the mean value becomes zero and the standard deviation becomes one

_Example_

Here there are no settings and so the normalisation defaults to MEANNORM. 

```json
{
  "name": "normalize_wav",
  "params": {}
}
```

Here, the target means and standard deviation are defined and the type is 3 - so  a ZSCORE normalisation. 


```json
{
    "name": "normalize_wav",
    "params": {
          "mean": 0.0,
          "std": 1.0,
          "type": 3
     }
}
```

### FILTER (filter)

Filter a waveform using a Butterworth or Chebyshev filter. 

<p>

_parameters_

```filtertype``` low pass = 0, high pass = 1, band pass = 2

```order ``` the order of the filter

```filtermethod ``` the filter method to use. Butterworth = 0, Chebyshev = 1

```lowcut ``` the low cut frequency in Hz - ignored when using low pass filtertype

```highcut``` the high cut frequency in Hz - ignored when using high pass filtertype

_Example_

A band pass filter between 10 and 20000 Hz. 

```json
{
  "name": "filter_wav",
  "params": {
   "lowcut": 10,
   "highcut": 20000,
   "filtertype": 1,
   "filtermethod": 2,
   "order": 2
  }
}
```

## SPECTROGRAM (spectrogram)

Converts a waveform to a spectrogram

_parameters_


```fft``` the FFT length in samples

```hop``` the FFT hop in samples. The hop is the number of samples from the start of the last FFT window to move- so a hop the same as fft means windows do not overlap. 


_Example_

```json
 {
  "name": "spectrogram",
  "params": {
   "fft": 1024,
   "hop": 8
  }
 }
```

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