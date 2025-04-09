# Deep Learning JSON format

## Introduction

The PAMGuard deep learning module is able to import most Tensorflow, PyTorch or ONNX models. However, for PAMGuard to be able to use these models for species classificaiton it needs to know what particular type of input a model requires and how to convert sounds or detections into that input. These inputs and subsequent outputs can be different for each model and so PAMGuard requires an additonal snippet of metadata attached to every model to be able to successfully import and use different deep learning classifiers. 

## Deep learning metadata 

PAMGuard has multiple ways to import models, however, they all require this metadata which is always provided in a JSON format, usually from a small file zipped up with each model. The JSON file tells PAMGuard what type of deep learning model is being imported, what the raw data input is, how to convert that input into the required input for the model and then what the output is. The following is a step by step guide of the JSON format. 

### Deep learning JSON format - the basics

The JSON format rewuires 