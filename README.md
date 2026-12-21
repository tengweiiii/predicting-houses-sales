# predicting-houses-sales
In this assignment, you are a Data Analyst working at a Real Estate Investment Trust. The Trust would like to start investing in Residential real estate. You are tasked with determining the market price of a house given a set of features. You will analyze and predict housing prices using attributes or features such as square footage, number of bedrooms, number of floors, and so on. A template notebook is provided in the lab; your job is to complete the ten questions. Some hints to the questions are given in the template notebook.

## Dataset Used in this Assignment
The dataset contains house sale prices for King County, which includes Seattle. It includes homes sold between May 2014 and May 2015. It was taken from [here](https://www.kaggle.com/harlfoxem/housesalesprediction?utm_medium=Exinfluencer&utm_source=Exinfluencer&utm_content=000026UJ&utm_term=10006555&utm_id=NA-SkillsNetwork-wwwcourseraorg-SkillsNetworkCoursesIBMDeveloperSkillsNetworkDA0101ENSkillsNetwork20235326-2022-01-01). It was also slightly modified for the purposes of this course. 

## Question 1

Your team has developed a regression model to predict house prices based on a dataset with features like square footage, grade, and waterfront view status. After cleaning and preparing the data, you obtained the following key outputs:

| Metric | Value |
|:---|:---|
| Training R² | 0.91 |
| Test R² | 0.68 |
| MSE (Test) | 28,500 |
| Residual Pattern | Increasing spread with higher predicted prices |

Use these indicators to answer the following in **250–350 words**:

1. Interpret what the model’s performance metrics suggest.
2. Identify two potential data issues or model limitations revealed by these results.
3. Recommend at least **three** improvement strategies, explaining how each would address the identified issues.
4. Conclude with a brief reflection (2–3 sentences) on how these findings connect to model refinement in real-world data analysis.

Conclude with a brief reflection (2–3 sentences) on how these findings connect to model refinement in real-world data analysis.

## Answer

The regression model achieved a training R² of 0.91, indicating that it explains approximately 91% of the variation in house prices within the training dataset. However, the test R² dropped to 0.68, meaning that the model explains only 68% of the variation in unseen data. This difference suggests that the model may be overfitting the training data and does not generalize as effectively to new observations. The test Mean Squared Error (MSE) of 28,500 indicates that there are prediction errors, although its practical significance depends on the scale and units of house prices. Additionally, the residual pattern shows an increasing spread at higher predicted prices, suggesting heteroscedasticity, where prediction errors become larger for more expensive properties.

Two potential issues can be identified from these results. First, **overfitting** may occur because the model performs significantly better on training data than testing data. This could be caused by excessive model complexity or insufficient regularisation. Second, **heteroscedasticity** suggests that the model does not maintain consistent prediction accuracy across different house price ranges. This may be due to differences in property characteristics, location, or market value that are not fully captured by the selected features.

Several strategies can improve the model's performance:

1. **Apply regularization techniques:** Use Ridge or Lasso Regression to reduce model complexity and prevent overfitting by penalizing excessively large coefficients.

2. **Perform feature engineering and selection:** Identify important variables such as square footage, grade, waterfront status, and location. Introduce relevant interaction terms or remove irrelevant features to improve predictive performance.

3. **Transform the target variable:** Apply a logarithmic transformation to house prices to reduce skewness and potentially stabilise the residual variance, particularly for expensive properties.

4. **Use cross-validation:** Apply k-fold cross-validation to evaluate model performance across different data subsets and obtain a more reliable estimate of its ability to generalise.

In conclusion, these findings demonstrate that achieving high training accuracy does not necessarily indicate a reliable predictive model. Real-world data analysis requires continuous evaluation, refinement, and validation to ensure that models produce consistent and dependable predictions on unseen data.

### AI Graded Feedback
> You provide a very strong, well-structured response that clearly addresses all parts of the prompt. You correctly interpret the training R² of 0.91 and test R² of 0.68 as evidence of possible overfitting, and you sensibly note that the MSE’s practical meaning depends on the price scale. Your identification of overfitting and heteroscedasticity as two key issues is well supported by the metrics and the residual pattern description. The improvement strategies you propose—regularization, feature engineering/selection, target transformation, and cross-validation—are all appropriate and you explain how each one connects back to the identified issues, especially overfitting and non-constant variance. Your terminology is technically accurate and clearly used throughout. To push this even further, you could quantify or contextualize the MSE a bit more and explicitly tie each recommendation back to expected changes in the metrics, but overall your reasoning is coherent, complete, and insightful.
