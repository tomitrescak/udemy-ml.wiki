Regression models (both linear and non-linear) are used for predicting a real value, like salary for example. If your independent variable is time, then you are forecasting future values, otherwise your model is predicting present but unknown values. Regression technique vary from Linear Regression to SVR and Random Forests Regression.

# Regressions

General definition

<img width="740" alt="screen shot 2017-12-10 at 6 33 05 pm" src="https://user-images.githubusercontent.com/2682705/33802967-95be88c4-ddd8-11e7-8eb5-0cb00f2f8d6a.png">

# Simple Linear Regression

<img width="916" alt="screen shot 2017-12-10 at 6 35 22 pm" src="https://user-images.githubusercontent.com/2682705/33802984-015fb5e4-ddd9-11e7-858a-bafed8caa3f9.png">

### Ordinary Least Squares

Common Method for achieving linear regression

<img width="907" alt="screen shot 2017-12-10 at 6 53 25 pm" src="https://user-images.githubusercontent.com/2682705/33803082-7e71b7a6-dddb-11e7-938f-26cf92f1d83d.png">

# Multiple Linear Regression and Polynomial Regression

[Step-by-step-Blueprints-For-Building-Models.pdf](https://github.com/tomitrescak/udemy-ml/files/1566687/Step-by-step-Blueprints-For-Building-Models.pdf)

<img width="1026" alt="screen shot 2017-12-18 at 4 10 12 pm" src="https://user-images.githubusercontent.com/2682705/34090882-3eb94faa-e40e-11e7-9644-304c36436624.png">

Deciding on models might be a difficult task, but this is always the first step before you start any project on any model right.

This is usually how this is done.

1. Look at your data and the problem
2. See if any problems have been solved in the literature. What is the state-of-the art method in literature to solve this kind of problem.
     For example: Image-classification, the obvious answer is CNN
     Do this reasearch and narrow the possibilities to a few models.
3. Experiment on your data with these models and use cross-validation to generate metrics so that you know which model performs best for your task at hand.

# Random Decision trees

Create averages based on local splits

<img width="805" alt="screen shot 2017-12-20 at 9 15 21 am" src="https://user-images.githubusercontent.com/2682705/34181466-5d4a94ca-e566-11e7-968f-0753b34e5ec1.png">

<img width="799" alt="screen shot 2017-12-20 at 9 15 32 am" src="https://user-images.githubusercontent.com/2682705/34181469-5f05ae8a-e566-11e7-8880-57fd963d6b68.png">

# Random Forest

More robust, less susceptible to dataset changes

<img width="1257" alt="screen shot 2017-12-20 at 9 17 41 am" src="https://user-images.githubusercontent.com/2682705/34181546-ad384ed2-e566-11e7-9a01-61c0ef8d86b1.png">

## Regression Performance

<img width="1093" alt="screen shot 2017-12-20 at 10 51 40 am" src="https://user-images.githubusercontent.com/2682705/34184426-d3337c94-e573-11e7-822f-fc87cac571e6.png">

This helps us to detect how many regressors (independent variables) should we use

<img width="1175" alt="screen shot 2017-12-20 at 11 03 42 am" src="https://user-images.githubusercontent.com/2682705/34184739-78bf450c-e575-11e7-96d0-7f4ecb92315c.png">

<img width="904" alt="screen shot 2017-12-20 at 11 05 40 am" src="https://user-images.githubusercontent.com/2682705/34184791-c06aa7ac-e575-11e7-9f85-00884e700e09.png">