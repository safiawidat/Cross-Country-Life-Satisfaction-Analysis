# Cross-Country-Life-Satisfaction-Analysis
Life Satisfaction Across Countries
Which factors predict life satisfaction, and does their relative importance differ between societies?
Final project report

Loreen Hubeishie     -     Safi Awidat

1. Background and research question
Reported life satisfaction is one way to study well-being. Previous research has linked life evaluations with economic circumstances, health and relationships Our question is not simply whether these factors are correlated with satisfaction, but whether their relative predictive contributions look similar across countries. This question is relevant to the general public because the answer may help explain why the same circumstances relate to life satisfaction differently in different societies.
Research question: Which economic, health and social/lifestyle factors are most strongly associated with reported life satisfaction, and does their relative predictive importance differ between societies? We study survey associations and predictions, not cause and effect.
The cross-country comparison is the main result, and the pooled regression model is a tool for producing it. We also use official survey weights, country-level held-out testing, a mean baseline, coded variables, and explicit missing-value treatment. The selected social questions measure the importance respondents give to activities and relationships, not actual social support or relationship quality.

2. Data and preparation
Our source is the original Joint European Values Study / World Values Survey (EVS/WVS), Version 5.0.0 (24 June 2024),
It contains 156,658 individual respondents, 231 harmonized columns, 92 countries/territories and 102 national survey samples. The release is labeled 2017–2022 but also includes Indian interviews collected in 2023. Each row represents one respondent.
The target A170 is life satisfaction on a 1–10 ordered scale. We treat its values as approximately equally spaced for regression,.We exclude 836 invalid target responses and keep 155,822 respondents before splitting. For predictors, non-substantive negative codes (−1 to −5, including “don’t know,” “no answer” and “not asked”) and answers outside documented ranges become missing values. We never impute the target. Predictor medians or most frequent categories are learned in the relevant training fold, and nominal variables are one-hot encoded. These operations are not fitted on the final test countries.
Data-quality correction: in Iraq the WVS income item equals the life-satisfaction answer for approximately 88% of respondents with valid answers (within-country correlation ≈ 0.97). This is an unusually high match, and the release errata does not document it. Rather than use a potentially contaminated predictor, we mark Iraq’s income as missing while keeping other valid responses. Portugal also has no valid income item; missing-income values are imputed during model fitting, but neither country receives an invented observed average for clustering.
Predictor block	Items and original survey codes	Treatment
Economic	Income X047_WVS7 / X047E_EVS5; employment X028	Income 1–10; employment one-hot
Health	Self-rated health A009	Reverse 1–5 (high = better health)
Social / lifestyle	Family A001; friends A002; leisure A003; work A005	Reverse 1–4 (high = more important)
Demographic controls	Age X003; sex X001; education X025R; marital X007	Age and education numeric; sex/marital one-hot
Income does not measure the same quantity across sources: the WVS question is subjective household-income placement, while EVS records net-income deciles. We interpret it only as approximate relative economic position. Country, survey study and collection year are used for splitting or diagnostics, not predictors. The similar well-being question A008 (happiness) is excluded to avoid a near-duplicate target.

3. Methods
Survey weighting. We use gwght × wght_eq1000, normalized within each country–study survey and then divided equally among surveys from the same country. This gives each country total analytical weight 1, avoiding overrepresentation of large national samples or double-counting countries with both EVS and WVS surveys. We rescale training weights to mean 1 when fitting. Means and error metrics are weighted; respondent and country counts are unweighted. These estimates summarize equally weighted countries, not a population-representative “average world person.”
Training and selection. A GroupShuffleSplit with test_size = 0.20, random_state = 42 reserves 19 entire countries for the final test (33,117 respondents); the remaining 73 countries (122,705 respondents) are used for training and five-fold GroupKFold tuning. No country appears in both. The mean baseline always predicts the weighted training mean. We compare weighted multiple linear regression, Decision Tree and Random Forest regression, selecting the model and hyperparameters using the lowest mean weighted cross-validation MSE, without looking at the final test outcome.
The Decision Tree searches max_depth {4, 8, 12} and min_samples_leaf {30, 100}. The Random Forest uses 100 trees, max_features = 0.8, and searches max_depth {10, 18} and min_samples_leaf {10, 40}. Linear predictors are scaled using training data (with weighted numeric scaling). We report weighted MAE, RMSE and R². Random Forest, a combination of many decision trees, can model nonlinear patterns and interactions that the linear model may miss.
Explainability and society comparison. For the trained model, we compute weighted increases in MSE when selected predictors are permuted within each held-out country. We permute the four groups separately: economic, health, social/lifestyle and demographic controls. Preserving the country grouping avoids changing the proportion of responses from each country. Five permutations give a descriptive spread, not confidence intervals. We also inspect coefficients, tree importance and supplementary global/local SHAP explanations.
As a complementary unsupervised analysis, we form observed survey-weighted national profiles from income, health and the four lifestyle priorities, standardize the six measures, and compare K-Means solutions for K = 2…8 by silhouette score. Life satisfaction is excluded from the clustering inputs and summarized afterward. PCA provides a two-dimensional display. This clustering is exploratory and does not influence prediction or tuning.

4. Results
Exploratory distributions and simple associations were calculated using training countries only; no information from test countries was used to select predictors or tune models. The training-only distribution of the 1–10 target is shown below.
 
Exploratory figure. Training-country life satisfaction distribution, using the survey weights specified in Notebook





4.1 Prediction on countries unseen during training
Model	Weighted MAE	Weighted RMSE	Weighted R²
Mean baseline	1.806	2.241	-0.007
Linear regression	1.673	2.106	0.111
Decision Tree	1.674	2.114	0.104
Random Forest	1.666	2.102	0.114
Training-country validation selected Linear regression. Its final held-out-country RMSE was 2.106 (baseline 2.241), a 6.0% reduction. MAE was 1.673 satisfaction points and R² was 0.111. Thus the model beats a naive constant prediction but leaves substantial respondent-level variation unexplained. Similar scores across the stronger models should not be interpreted as a large advantage for one algorithm.
 
Figure 1. Weighted test RMSE on countries excluded from both fitting and tuning. Lower is better.
4.2 Important predictors
The three highest individual held-out permutation scores were Health, Income, Age. A positive score means that predictions become worse when that variable is shuffled within countries, so the trained model relies on it. SHAP and linear coefficients offer complementary descriptions, but none establishes what would happen if someone changed their health, income or lifestyle.
 
Figure 2. Weighted increase in test MSE after within-country permutation of each individual predictor.
4.3 Main finding: comparison between countries
For the 19 held-out countries, the strongest main block was health in 19, economic in 0 and social/lifestyle in 0. Complete rank orders were: 17 countries: Health > Economic > Social/lifestyle; 2 countries: Health > Social/lifestyle > Economic. The trained model improved on baseline RMSE in 15 of 19 countries. The top-versus-second importance margin ranged from 0.088 to 1.167 weighted MSE points.
This comparison does not demonstrate different causal effects by nationality. We apply one common fitted model to different test-country samples; block scores depend on within-country variation, correlated predictors and model fit. Small score margins do not establish a reliable ranking difference, and five permutations are not a bootstrap of respondents. We therefore describe stability or differences only within the tested countries and measures.
 
Figure 3. Within-country block permutation importance for every unseen test country (weighted MSE increase).








4.4 Sensitivity checks and descriptive clusters
Check	Test countries	Weighted RMSE	Its baseline RMSE
Without Income	19	2.121	2.241
Complete cases	19	2.090	2.231
EVS only	9	1.977	2.211
WVS only	12	2.167	2.271
Without Work	19	2.106	2.241
5 of 5 sensitivity checks outperformed their own baseline. These checks exclude income or Work, use complete cases, or restrict analyses to EVS/WVS separately. The EVS and WVS populations differ, so differences in their RMSE values cannot be attributed exclusively to the questionnaires. Complete-case analysis changes the study sample, and excluding income does not by itself prove that every country block ranking remains the same.
K-Means formed 2 clusters from 90 usable national profiles (silhouette = 0.202); the first two PCA components explained 60.1% of the standardized profile variation. Countries missing the observed income profile are omitted from this supplementary analysis. Cluster membership is a descriptive summary of national averages, not a type assigned to individual people.
Figure 4. K-Means centers in standardized units; zero is the cross-country average profile.

5. Discussion and limitations
Our results address the proposal’s less-trivial question: whether the relative predictive reliance on economic, health and lifestyle variables looks similar across societies, rather than merely repeating known associations in pooled data. Holding out entire countries provides a meaningful check of transfer to new societies, while the naive baseline shows whether predicting better than the mean is possible. The chosen regression models capture only a limited part of the variation, so they should not be used to make strong personal recommendations.
Several limits affect interpretation. The data are observational and collected at different times, including pandemic years, so relationships are not causal. Health and life satisfaction are both self-reported; their association may partly reflect respondents’ general outlook. Different income definitions make comparisons approximate. Our four “social/lifestyle” variables ask about priorities rather than actual contact or support. The anomalous Iraq income item required a conservative missing-value decision. The ordinal 1–10 satisfaction scale is modeled numerically; imputation may reduce country differences; country-balanced weights are not a true world-population estimate. Countries may differ in culture and response styles, and the model omits many relevant factors.
Finally, the main permutation experiment studies one common pooled model in a limited set of held-out countries; it does not formally estimate the uncertainty of country-specific mechanisms. Block sizes and predictor correlations also influence importance. Clusters may be unstable if we change the variables or weight choices, especially when silhouette scores are low. A next study could repeat country-grouped splits, use direct social-support measures, improve income harmonization, and consider multilevel or ordinal approaches and survey-design uncertainty. These extensions are beyond the scope of this course submission.


References
1.	EVS/WVS (2022). Joint EVS/WVS 2017–2022 Dataset, Version 5.0.0 (2024-06-24). JD Systems Institute & WVSA. https://doi.org/10.14281/18241.26 Codebook: variable definitions, weighting table, and income harmonization notes.
2.	Helliwell, J. F., Aknin, L. B., Huang, H., et al. (2025). Caring and sharing: Global analysis of happiness and kindness. World Happiness Report 2025, Chapter 2. https://doi.org/10.18724/whr-31zp-ga37
3.	Easterlin, R. A. (1974). Does Economic Growth Improve the Human Lot? Some Empirical Evidence. In P. A. David & M. W. Reder (Eds.), Nations and Households in Economic Growth, pp. 89–125. https://doi.org/10.1016/B978-0-12-205050-3.50008-7


