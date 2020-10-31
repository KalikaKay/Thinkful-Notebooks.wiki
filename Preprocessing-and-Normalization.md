This project requires consistent behavior across as many variables as I can muster.

Use an encoder in the [preprocessing module](https://scikit-learn.org/stable/modules/classes.html#module-sklearn.preprocessing) of SKlearn to use PCA.
* Give this a [skim](https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1006907&type=printable) for help with encoding selection.
* In the interest of simplicity, OneHotEncoding dummy variables should be sufficient. This should be done before the split.  

After encoding the variables perform the following:
* Create and assign the feature selection variable. Fit on feature selection, transform on the training and test data.
* Check for balance. Resample the data, if necessary.
* Perform principle component analysis. 
* Normalize/Scale the data. 