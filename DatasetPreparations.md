# Data Preprocessing

Useful libraries to import and process datasets

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

## Importing the dataset from CSV.
Notation `[a:b,c:d]` means: rows a:b and columns c:d. Providing -1 means, one column from right

```python
dataset = pd.read_csv('Data.csv')
X = dataset.iloc[:, :-1].values
y = dataset.iloc[:, 3].values
```

## Categorical Data

We need to encode string categories as integers

```python
# independent variables
from sklearn.preprocessing import LabelEncoder, OneHotEncoder
labelencoder_X = LabelEncoder()
X[:, 0] = labelencoder_X.fit_transform(X[:, 0])

# dependent variables
labelencoder_Y = LabelEncoder()
y = labelencoder_Y.fit_transform(y)
```

Further we need to encode the belonging to set as [1,0] values in individual columns. This is due to not detecting correlations for increasing order of values, rather really focus on belonging to a specific set:

```python
onehotencoder = OneHotEncoder(categorical_features=[0]);
X = onehotencoder.fit_transform(X).toarray()
```

## Splitting the dataset

We can easily split the dataset into training and test data as following:

```python
# Splitting the dataset into the Training set and Test set
from sklearn.cross_validation import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)
```

## Feature scaling

We need to scale the features to the same Euclidean space so that their big differences do not interfere with euclidean distances. We can do this via:

<img width="645" alt="screen shot 2017-12-10 at 4 46 30 pm" src="https://user-images.githubusercontent.com/2682705/33802363-ce391e30-ddc9-11e7-8ee4-737f0771b6f2.png">

```python
from sklearn.preprocessing import StandardScaler
sc_X = StandardScaler()
X_train = sc_X.fit_transform(X_train)
X_test = sc_X.transform(X_test)
sc_y = StandardScaler()
y_train = sc_y.fit_transform(y_train)
```
