EDA for categorical variables:
The data set for this project consists of many features, most of which are categorical. It is therefore important to understand the characteristics of various categories within these features, and they relate to the house price variable. 

The EDA that we refer to for this purpose, is called the eda_raw_plots_features. This EDA plot looks into the distribution of the categorical variable as well as its relationship with the house prices using box plots. It is important to note that this plot represents any NAs in categorical features as Unavailable category. This is done so as to ensure that we get to see a complete picture of each feature without discarding its missing values. This also helps in understanding how well we can extract relationships with the limited data we have.

The idea is to have a look at both the sample size/distribution of the various categories within these features and the impact they have on the house price. The logic that I have adopted while evaluating the importance of each category within the feature, is whether 1. does this category have a stand-out impact on the house prices? and if so, 2. how big is the impact, based on its sample size/distribution

Based on these two driving factors, I could largely categorize all categorical features into 3 different types:
1. the various categories within these features have no differing impact on the house prices, ex: Street, LandCountour etc.
2. there are one or two categories that stand out in its impact and magnitude (as per distribution) ex: MSZoning, PoolQC etc.
3. all categories have a significantly differing impact on house prices ex: Neighbourhood, MSSubClass

While features in the first bucket are dropped, the ones in the second and third buckets are systematically clubbed to utilize the differing impact they have on the house prices. This kind of clubbing of categories not only helps in strengthening the underlying relationship between the feature and house prices, but also helps with reducing its cardinality. This way, we are making sure to reduce the dimensionality without neglecting to capture important patterns and relationships. All these data manipulations are done with the dtp.py script using the categorical_recoding mapping table.

![eda_raw_plots_features](https://github.com/user-attachments/assets/a5497a09-d477-480a-bb06-bac52c2593af)