 I apply a similar approach to numerical features, as with the categorical features. The EDA plots consist of the exact same histograms and boxplots. 
Before generating these plots, I played around with creating some new meaningful variables like:

    data['YrlastReno'] = data[['YearBuilt','YearRemodAdd']].max(axis=1)
    data['TotalBath'] =data['BsmtFullBath'] + data['FullBath'] + 0.5 * data['BsmtHalfBath'] + 0.5 * data['HalfBath']
    data['TotalSF'] = data['TotalBsmtSF'] + data['1stFlrSF'] + data['2ndFlrSF']

While the YrLastReno feature was create to understand the impact of the latest renovation year on the SalePrice; TotalBath and TotalSF features were created to aggregate the number of baths and total living area of the house itself. Particularly, these aggregated features were created to encapsulate the idea of 'size' of the house within fewer and more meaningful features.

Once this is done, we dive into the EDA plots which can be found in eda_plot_numerical_features.png. A common pattern that we observe across the features that denote year or size of the house tend to have an increasing relationship with the Sale Price, especially turning exponential towards the highest values. We can clearly observe this in the boxplots for TotalSF, GarageYrBuilt and YrlastReno. This is an important insight as it not only shows the positive relationship between these features and the Sale Price, but it also shows the exponential nature in it. 

After carefully examining the EDA, we can broadly segregate the features into three piles:
1. features that have almost no impact on Sale Prices, ex: PoolArea, MoSold, YrSold etc.
2. features that have an impact on the Sale Price but are possibly correlated with other features (from the third pile), ex: GarageCars, YearBuilt, GrLivArea etc.
3. features that have a definitive impact on the Sale Price, ex: TotalSF, YrlastReno

We keep features from the third pile while, getting rid of features from the second and first pile for the time being. The reason I say time being is because, it is difficult to definitively say if features from the second group will not be useful since we clearly see the impact they have on the Sale Price. The only reason to discard these features for now is because, intuitively features from the 3rd pile are more informative than those in pile two. (Pile 3 features encapsulate the same meaning of size or year that are present in features from pile 2)

![eda_plots_numerical_features](https://github.com/user-attachments/assets/4b89e708-11f5-445f-850c-29f201d4f0a7)