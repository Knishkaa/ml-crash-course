# ML Crash Course

My exercises and notes from Google's [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course).

## Progress
- [x] Linear Regression: linear models, loss (MAE, MSE, RMSE), gradient descent, hyperparameters
- [ ] Logistic Regression
- [ ] Classification
- [ ] Numerical Data
- [ ] Categorical Data
- [ ] Datasets, Generalization & Overfitting
- [ ] Neural Networks

## Notes
### Linear Regression
- Model: prediction = w·x + b
- Loss measures how wrong the model is. MSE squares errors, so outliers pull the model more than with MAE.
- Gradient descent: compute the slope of the loss, step the opposite way, repeat until the loss stops dropping (convergence).
- Learning rate: too small = slow, too big = loss bounces and never converges.
