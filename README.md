# MRI_images_ML
Deep learning model for classifying dementia severity using MRI scan images. 

This code develops a CNN to classify MRI brain scans into 3 categories: no impairment, mild impairment and moderate impairment.
This model is trained on a labelled MRI scan dataset, and predicts the degree of impairment with a high 99.6% accuracy. Data preprocessing, model training, evaluation and visualisation of performance metrics all included. 

The MRI images are classified into 3 categories:
1. NoImpairment- subjects with no signs of dementia
2. MildImpairment- subjects with mild symptoms of dementia
3. ModerateImpairment- subjects with moderate dementia 

Model is built using tensorflow on preprocessed images, resized and normalised, and split into test and training sets.
