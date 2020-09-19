Welcome to the kaggle_pulmonary_fibrosis wiki!

traditional time series / regression methods can't be used

gap filling 
active ML for regression

can we increase the data - metadata from the images

relate 
* ct scan
* week when 1st fvc done
* fvc measurement

features in low dimensions:
images: color intensity, symmetry
rest from tabular data

https://www.kaggle.com/ulrich07/osic-multiple-quantile-regression-starter 

https://www.kaggle.com/carlossouza/end-to-end-model-ct-scans-tabular 
for auto encoder training we can start from:
https://www.kaggle.com/carlossouza/osic-autoencoder-training


CNN: 2 layers: 1 layer extract features from autoencoder from images; layer 2 extract tabular features: 
segmentation models
combine extracted features from both and then predict

TIME SERIES MODEL: Week 0 : image features ; other weeks: tabular features; 
fit time series model and do gap filling or prediction

Questions - RG
* should we include the scenario where their is no dicom data from a test patient? 
* separate model for each patient (time series analysis: prediction for single patient and keep in mind the correlation among other patients)
* error b/w predicted and given FVC and use that diff. to scale the predicted values