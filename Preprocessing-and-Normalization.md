This project requires consistent behavior across as many variables as I can muster.

Use an encoder in the [preprocessing module](https://scikit-learn.org/stable/modules/classes.html#module-sklearn.preprocessing) of SKlearn to use SelectKBest for feature selection and PCA.

After encoding the variables perform the following:
* Create and assign the feature selection variable. Fit on feature selection, transform on the training and test data.
* Check for balance. Resample the data, if necessary.
* Perform principle component analysis. 
* Normalize/Scale the data. 