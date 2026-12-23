# Machine Learning

# Basics

## Supervised:

If u have both input and output, based on which want to do prediction, its called supervised

- Regression: If the returned output is numerical its called Regression. Ex: IQ, CGPA are inputs, return/prediction of package which is numerical
- Classification:
    - If its not numerical then its classification. For the same above example predicting if student will be placed.
    - Classification predicts categories which are small in no, meaning small set of output possibilities

## UnSupervised:

If u have only input then its un-supervised. Find some patterns or interesting in un-labelled data

- Clustering:
    - Consider the same example, there is no output column like package/placement, the 2 inputs can be put in a chart. It can be grouped/clustered together and add labels to it. This will make it suitable for supervised learning. This can work on n-dimensions.
    - Realtime Use cases:
        - Google news: is an realtime example of grouping or clustering news
        - DNA microarray
- Dimensionality reduction/Feature extraction.: If the no of inputs/dimension are bigger, this helps to reduce it. There might be multiple reasons like adding new dimensions might not improve predictability and all. Ex: No of rooms, No of washrooms are the columns can be reduced to SquareFeet.  One of the algo is PCA. This also helps in visualisation to draw 3D graphs.
- Anamoly detection: Find unusual data points
- Association Rule learning: https://tdwi.org/articles/2016/11/15/beer-and-diapers-impossible-correlation.aspx
- Semi-Supervised
- Reinforcement

## Learning Types

- Batch/Offline: One time train with full data set, majorly ran in local machines
- Online: Incremental training, useful for
    - Where there is  concept drift?
    - Cost effective
    - Fast solution
    - Popular libraries
        - River: https://github.com/online-ml/river
        - Vowpal wabbit: https://vowpalwabbit.org/

## How ML learn

- Memorizing/Instance based learning: There is no actual learning in here. Instead it has the data provided, will wait for new data point. Once provided will predict based on k-nearest(KNN) algos as an example.
    - Prepare data required
    - Do not train at start instead waits till query, still no training
    - No model as there is no training
    - No generalisation before scoring, until query is received
    - Predict unseen scoring only through using training data only
    - Cannot remove training data as based on this only new queries are answered.
    - May not have explicit model form
    - Storage is more as training data needs to stored
    - Called as lazy learners.
- Generalising/Model based learning: Tries to find mathematical relationship between input an output based on that it will classify new data points.
    - Prepare data required
    - Train model data to estimate parameters or discover patterns like math equation
    - Stores the model in suitable form.
    - Generalise the rules before data
    - Predict unseen scoring instance using model and not using training data.
    - Can discard training data once model is training. This makes sense as math equation are derived so no training data required.
    - Required known model form
    - Requires less storage because training data can be removed
- Challenges in ML
    - Data Collection
    - Insufficient data or labelled data: 2 models, one with bigger data set most of the time wins
    - Non Representative data: Ex: If data is not diversive/sampling might give wrong prediction using linear regression.
    - Poor quality data
    - Irrelevant features
    - Overfitting
    - Underfitting
    - Software integration
    - Offline learning/Deployment
    - Cost

## Cost Functions:

- Also called as loss function, which is math function used in ML to quantify the error produced by the ML Model.
- Types:
    - MAE(Mean Absolute Error):
    - MSE(Mean Squared Error):
    - RMSE(Root mean squared error):
    - R2 score
    - Adjusted R2 score

## MLDLC

- Frame the problem
- Gathering Data
- Data pre-processing
- Exploring Data analysis
- Feature Engineering,
- Model Training, evaluation
- Deployment
- Testing
- Optimise

## Exploratory Data Analysis

EDA stands for **Exploratory Data Analysis**. It is the step where you examine a dataset before modeling, to understand its structure, quality, and patterns.

- Univariate: Understand a single column's distribution, center, spread, and outliers.
    - Numerical: Mean, median, std, skewness, kurtosis; histogram, KDE, box plot
    - Categorical: Frequency counts, percentages; bar chart, pie chart
- BiVariate: find relationships between a pair of variables, especially a feature and the target.
    - Numerical Vs Numerical: Scatter plot, correlation (Pearson, Spearman)
    - Numerical Vs Categorical: Box or violin plot by group, group-wise mean, t-test/ANOVA
    - Categorical Vs Categorical: Cross-tab, stacked bar chart, chi-square test
- Mulit-Variate: understand interactions and combined effects
    - Pair plots, correlation heatmaps
    - Scatter plots colored by the target, such as `iq` vs `cgpa` with color by `placement`
    - PCA or t-SNE for visualization
    - Multicollinearity checks (VIF)
- 

# Tensor

- Container data structure used to store numbers.
    - 0D Tensor/Scalar:  A single number with magnitude only and no direction or axes. Ex: 64 or 3.14
    - 1D Tensor/Vector: An ordered array of numbers arranged along a single axis. Ex: [1,2,3]
    - 2D Tensor/Matrix: A rectangular grid of numbers arranged in rows and columns (two axes). Ex: [[1,2,3], [4,5,6]]
    - No of dimensions = Rank = Axis
    - Shape = no of items in row or column. Ex: 3*3 matrix is 3*3
    - Size = No of items. Ex: 3*3 = 9

# Terminolgy

- Training Set: Data used to train the model

# TODOS:

- List instance vs model based algos.
- Explore/Research on Real time ML for B2B and B2C
- Tensors
- Statistics
    - Confidence interval
    - Probability denstiy function(PDF)
- Algos:
    - Linear Regression:
    - Logistic Regression: Sigmoid function
- Cost functions
- Gradient Descent
- Learning rate
- Vectorisation
- Feature scaling:
    - To scale each features for easy comparision or traceability while using gradient descent. Ex: House cost prediction, sq. feet and no of bedrooms are 2 features. sq. feet ranges from 600 to 2000 meanwhile no of bedrooms from 1 to 5, as the ranging is very different, scaling makes it more easily navigable
    - Divide by max value of the range. 600/2000 = 0.3, so range is reduced to 0.3 to 1, meanwhile 1/5=0.2, range is now 02 to 1
    - mean normalisation
    - z-score normalisation
- Decision Boundary

# Links

- https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/