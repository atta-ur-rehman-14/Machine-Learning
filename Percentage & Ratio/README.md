# Percentage
### Example:
In a class 100 students in which 85 students are pass and 15 students are fail . Principal Ask the tacher tell me passing percetage of this class student.So, the answer is 85% students out ot 100% .
if total percentage is 101 then pass students percentage is in point so that is no correct.
# Uses in ML
- When we are creating model.we check how much prediction is true and false.
- How much True positive and How much Flase positive
# Percentage
60 run , 100 balls
60:100 ratio
60% strike rate

Since you're an athlete and a cricket fan, you probably know this well! In cricket, the strike rate for a batsman is a percentage that shows how many runs they score per 100 balls.

![Formula](image.png)
A 60% strike rate in a T20 would be a bit slow, but it might be a solid, steady performance in a Test match!

# Ratio
- Accuracy = (Corrected predictions/Total Predictions) * 100
- Precision = (True Positives/Total predictive positives)
- Recall = (True Positives/Total actual positives)
# Explain
Since you're studying model evaluation metrics, it's worth noting a small typo in the image: "Corrected predictions" should actually be "Correct predictions".

Also, to help you remember the difference between Precision and Recall, many data scientists use a Confusion Matrix.

`Precision` tells you: "Of all the times the model predicted 'Yes', how often was it actually 'Yes'?"

`Recall` tells you: "Of all the actual 'Yes' cases, how many did the model correctly find?"

percentage - out of 100 - how much happened
ration - comparison
a:b a/b

p = (part/whole) * 100
ration = part/whole
# Example
total = 100
correct = 90
wrong = 10
Accuracy = (90/100) * 100 = 90%

15 actual
precision = 15/20 = 0.75 = 75%

# understanfd logic
You are practicing how to measure the performance of a model. Here is a quick breakdown of what these numbers mean:

Accuracy (90%): This tells you that out of 100 total attempts, the model was right 90 times. It's the "big picture" metric.

Precision (75%): In example, the model likely predicted something 20 times, but only 15 of those were actually correct. Precision answers the question: "When the model says 'Yes', how often is it right?"

If you wanted to calculate Recall for the same data, you would need to know the total number of "Actual Positives" that existed in the whole dataset.
