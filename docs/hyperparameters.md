# Optimised Hyperparameters

These are the hyperparameters of the trained models shipped in this
repository. They were obtained by randomised search with five-fold
cross-validation on the training split, on Box-Cox plus z-score normalised
features.

| Model | Optimised hyperparameters |
|-------|---------------------------|
| EN (Elastic Net) | alpha = 0.048, l1_ratio = 0.30 |
| KRR (Kernel Ridge) | alpha = 0.070, gamma = 0.102 |
| KNN | n_neighbors = 9, weights = uniform, metric = Manhattan, p = 2 |
| SVR | kernel = rbf, C = 4.95, epsilon = 0.302, gamma = 0.100 |
| DT (Decision Tree) | criterion = squared_error, splitter = best, max_depth = 11, min_samples_split = 7, min_samples_leaf = 1, max_features = None |
| RF (Random Forest) | n_estimators = 1600, max_depth = 50, min_samples_split = 3, min_samples_leaf = 2, max_features = log2, bootstrap = False, criterion = friedman_mse |
| XGBoost | n_estimators = 1200, learning_rate = 0.03, max_depth = 6, min_child_weight = 5, gamma = 0.2, subsample = 0.6, colsample_bytree = 0.7, colsample_bylevel = 0.7, reg_lambda = 5, reg_alpha = 0 |

The hyperparameters are tied to the specific preprocessing pipeline (Box-Cox
plus z-score) used here. If the preprocessing is changed, the hyperparameters
should be re-tuned for the new input distribution.
