# Overview
Dataset.py is a simple python object which can be used to store multiple arrays of data such that the inputs are considered to be connected. 

For example, if you had an array of temperatures from different days, and an array of days, you could pass the array of temperatures and the array of days in and each day's temperature will be considered linked to that day when using the tests.

## Constructor
### `d = Dataset(*args)`
list|tuple|set|Dataset args:

Currently, only one set of data is accepted by the constructor, but support for more sets of data being a part of the Dataset concurrently is being worked on

## Features

### Current Functionality Note
the idea of using a Dataset object at all is fairly recent to the project, and so it has 
very limited functionality at the moment, but it is the ideal way to store and process data inside other statistical objects moving forward so support for it is being worked on

### find_x_bar(self)
this returns the average value of the dataset
 
_*nota bene: currently this takes the average of the one dataset that is stored but upon having multiple datasets this will take another argument which set of data to average, or by default it will average the first dataset_

### find_s(self)
this returns the standard deviation of the dataset

_*nota bene: currently this takes the standard deviation of the one dataset that is stored but upon having multiple datasets this will take another argument which set of data to find the standard deviation of, or by default it will operate on the first dataset_