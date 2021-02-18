# Conditions for collecting quality data
- Measure quality during 2 hours after the system is in some trouble
- Is there a **relationship** between the time when the **error occurs** and the time when the **quality occurs**?

### Approach
- Grouped errors by user ID and time, and check if quality has occurred at that time.
    - [user_id, datetime(hour), errtype 1, errtype 2…] [y=have_quality]
- RandomUnderSampling (135,000 * 2)
- Model: RandomForestClassifier

### Result
- Determine if quality has collected (time) on **83% accuracy**
    - **Error data occurrence and quality collection are related**
    - e.g.) error type 14, 15, 16, 31 related to quality collection

![image](https://user-images.githubusercontent.com/17453822/108416587-4090c600-7272-11eb-8116-dfe5928a9014.png)

### Limitations
- The error type detected does not have a significant impact on complaining
- Error type that have impact on complaining : 18, 19, 20, 21, 25


# The correlation between quality and errors
### Used Algorithms
- Pearson correlation coefficient
- Spearman's rank correlation coefficient

![image](https://user-images.githubusercontent.com/17453822/108416839-99605e80-7272-11eb-9a79-3be24610465f.png)

### Result
- There is a correlation between error and quality.
- Solving one of the two causes will resolve your complaint.


# Analysis of impact of quality value with error data on complaining
![image](https://user-images.githubusercontent.com/17453822/108417270-15f33d00-7273-11eb-8d2f-e4c5f8b3401a.png)

### Result
- Combination of Error data and quality figure increases the predictability of complaining 
- These combinations can be considered for feature selection.



