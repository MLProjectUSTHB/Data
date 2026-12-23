# Data
Data preparation and preprocessing 
* Removed the identifier columns, which are not useful for prediction.
* Converted a two-value features to binary (0/1).
* Applied a log transformation to reduce skew in some features.
* Encoded the target classes as numbers if necessary.
* Removed duplicate rows.
* Standardized the continuous features.
* Saved the cleaned dataset with the target as the last column.
