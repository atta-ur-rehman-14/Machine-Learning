# Mean,Median,Mode
### Example
In a class , A teacher teach 7 students which are given below:
60, 70, 80, 80, 85, 90, 100, 100

- Calculate overall average?
- Calculate middle student?
- Calculate score appeared?

`mean` = (x1 + x2 + .....xn)/n
`meadian` = middle value (if odd count), even middle 2 average
`mode` = most repeated value
--------------------------
# Questions
## Q NO.1: score = 10, 20, 30
- Mean: (10 + 20 + 30 + 20) / 4 = 80 / 4 = 20
- Median: Ordered: 10, 20, 20, 30.Middle average:(20 + 20) / 2 = 20
- Mode: 20 (it appears twice)
## Q No.2: 50, 70, 70, 90, 45, 76, 99, 88
### 1. Mean (Average)
To find the mean, we add all the numbers together and divide by the total count (n=8).

Sum: 50+70+70+90+45+76+99+88=588

Calculation:588/8 =73.5
Mean: 73.5

### 2. Median (Middle Value)
To find the median, we must first arrange the numbers in ascending order:
45, 50, 70, 70, 76, 88, 90, 99

Since there is an even number of values (8), we take the average of the two middle numbers (the 4th and 5th values):

Middle values: 70 and 76

Calculation: 70+76/2 =73

Median: 73

### 3. Mode (Most Repeated)
The mode is the value that appears most frequently in the set.
The number 70 appears twice.
All other numbers appear only once.
Mode: 70
# How can we used Means,Median,Mode in Machine Learning
# Example:
#### Use-1
In a school 100 student can take admission . from those students 95 boys and 5 girls. so there is no balance of gender
- Unbalanced gender dataset.
- Unbalanced dataset(model) give values but predict wrong 
  answer.
- Unbalanced dataset (model) give answer biased or unfair.
#### use-2: Compare Actual value vs Predicted Value
### Predicted Value
if a student asked his teacher to get marks 80 in the final exam out 100 marks.so, he gives prediction i can get 80 marks, that is prdicted value.
### Actual Value
so when the result has announced he see him result and get 60 marks.So, 60 is Actual value.

| Student   | Actual Value | Predicted value |  Error     |
|-----------|--------------|-----------------|------------|
| A         | 60           | 80              |   20       |
| B         | 90           | 95              |   -5       |
| c         | 55           | 70              |   15       |

Difference between Actual and Predicted value is How can we Analyze.

- actual value y_true = what really happened
- predicted value y_pred = what our model thinks will happen

## Tips
Since you're exploring y_{true} and y_{pred}, you're likely getting into Model Evaluation. The difference between these two values is called the Error or Residual.Goal: You want your y_{pred} to be as close to y_{true} as possible.Common Metric: To see how well your model is doing, you can calculate the Mean Absolute Error (MAE):
![Formula](image.png)

#### Use-3:Why It is Important
- Use to measure Performance
- used in Matrix like MAE(Mean Absolute Error),MSE(Mean Square 
  Error),Accuracy,Precision,recall and Classification
#### To Analyze Errors and Clean Outliers
##### Example : 
if i ask 100 emplyees tell me you salary
- 1 ask 30k 
- 2 ask 40k
- 3 ask 50k
- other ask 5lac (Outliers)
So, other is outlairs beacuse this value is far away from values
# Outliers: 
It is that value that id more maximum or more minimum compare to the rest of the data.(aisi value jo dataset ke normal pattern se bahar ho).
Cleaning outliers helps us model to learn stable pattern
# Example: [25, 27, 30, 28, 32, 29, 3000]
In this dataset, 3000 is the outlier because it is significantly different from the rest of the values (25, 27, 30, 28, 32, 29), which are all clustered closely together in the high 20s and low 30s.
![Outlier](image-1.png)

