Lab 4: Regression Analysis with Regularization Techniques

Purpose:

The purpose of this lab is to compare results betwen different regression models such as Simple Linear Regression, Multiple Linear Regression, Polynomial Regression, Ridge, and Lasso Regression, and provide insights on those individual models. 

Key Insights gained from the regression analysis: 

There are three insight that I have gained. One, disease progression cannot be captured by a single factor like BMI alone. Combining body metrics with other indicators like blood pressure and age is essential for reasonable predictive accuracy. Two, the linear models (Multiple Linear, Ridge, Lasso) consistently outperformed the Degree 2 polynomial model on the test set. This indicates that the true underlying relationships in this dataset are predominantly linear, and adding higher-order polynomial terms mostly introduces noise. Three, the fact that Lasso achieved the best test score by eliminating a feature proves that some variables in the dataset are redundant or noisy. Regularization is necessary to filter out unnecessary inputs and build a clean, generalizable model.

Challenge Encountered and How it Was Addressed:

One challenge that I have encountered were putting Ridge and Lasso Regression results together for each value of alpha. This was addressed by using for loop for each value of alpha and appending the results to an empty list. Then the list was converted into Pandas dataframe. 
