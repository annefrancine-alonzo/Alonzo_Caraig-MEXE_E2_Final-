<div align="center">

# Department of Electronics Engineering 
# Batangas State University - The National Engineering University 
# Bachelor of Science in Mechatronics Engineetring 
## Final Project in Electives 2


<div align="justify">
  
### Group Information 
* **Group Name :** AC-Alonzo_Caraig
* **Members :** Alonzo, Anne Francine B. (23-01520) | Caraig, Charles Edward R. (23-01535)
* **Topic :** Education - Impact of Social Media on Life
* **Video Link :**

### Data Set
* **Dataset Title :** Impact of Social Media on Life
* **Source (URL or reference) :** https://www.kaggle.com/datasets/harishyadav0506/impact-of-social-media-on-life
* **Cleaned File Location (Midterm) :** https://github.com/MikkoDT/MEXE_Electives_2_MEXE_4102_Midterm_Project_Data_Preprocessing_2026_2027/edit/main/Alonzo_Caraig_Impact%20of%20Social%20Media%20on%20Life/README.md
* **Number of rows and columns after clearing :** Rows : 4500; Columns: 23

### The Prediction Number
* **Target column:** Overall Impact 
* **Input columns :** Age, Academic Level, Daily Usage Hours, Sleep Duration, Sleep Quality, Stress Score, Mental Health Index, and GPA
* **Is this a number or a class?** Class (Categorical Prediction)
  
### Model
* **Model used:** Multinomial Logistic Regression
* **Why this model fits our target columns?**
 <br> Logistic Regression is appropriate because the target variable, Overall_Impact, represents categorical outcomes rather than continuous numerical values. Multinomial Logistic Regression can classify students into Negative, Neutral, or Beneficial categories based on their social media usage, sleeping habits, mental health, and academic performance.
* **Feature scaling used (yes or no, and why?)**
 <br> Yes, StandardScaler is appropriate for scaling numerical input variables because they have different measurement ranges. It helps prevent variables with larger numerical scales from disproportionately influencing the model.
  
### Results 
* **Metrics :** Confusion Matrix
* **What the numbers mean our topic?**
 <br> Rows are the actual impact and columns are the predicted impact (Negative, Neutral, Beneficial). The diagonal (31, 112, 749) are the correct predictions,  where social media has a negative (31), neutral (112), and beneficial (749) impact on students' lives, together that is 892 of 900 (99.1%). The only errors are 8 borderline cases, where 5 Neutral predicted as Beneficial, 2 Beneficial predicted as Neutral, and 1 Neutral predicted as Negative.
* **Image results**
  ![Metrics](results/metrics.png)
  
### Testing on new data 
* List of new data point, the input values, the prediction and whether it makes sense.

| Student | What the inputs mean | Prediction |
|---|---|---|
| **A – Balanced Undergrad** | 20-yr-old female undergrad, Instagram on a smartphone, 3 h/day (+0.5 h weekends), 8 h sleep of good quality (4/5), no late-night use, rarely compares herself, low stress (10/40), mental health index 85, GPA 3.6 | Beneficial |
| **B – Heavy-use Undergrad** | 21-yr-old male undergrad, TikTok on a smartphone, 9 h/day (+3 h weekends), only 5 h poor-quality sleep (2/5), late-night use, always compares himself, high stress (30/40), mental health index 45, GPA 2.4 | Negative |
| **C – Moderate Postgrad** | 24-yr-old non-binary postgrad, LinkedIn on a laptop, 2 h/day (+0.5 h weekends), 7 h sleep (4/5), no late-night use, sometimes compares, stress 15/40, mental health index 78, GPA 3.8 | Beneficial |

### Limitations and Responsible use 
* What this model should not be used for?
<br> It should not be used to determine a student's mental health, grades, discipline or labeling a real person as "Negative." It is a model trained on survey-style data, not a clinical or decision-making tool. 
* Who could be harmed if the prediction is wrong, and how badly?
<br> a student wrongly labeled Beneficial may miss support they need, and one wrongly labeled Negative could have their usage restricted unfairly. The Negative class is the smallest, so a wrong call there could hurt students badly even though the overall accuracy is high.
* What in the data could make the model unfair or biased?
<br> The classes are heavily imbalanced, so the model sees few Negative examples. The data may not represent all ages, courses, countries or platforms. The labels also seem to follow simple rules on usage, sleep, stress and mental health where the predicted probabilities are almost always near 0 or 1, so the model may not include real-world cause and effect.
* What you would need before anyone could trust this a real system?
  
### Key Insights 
- Relationship between daily social media usage and sleep duration.
- Association between social media usage and perceived stress.
- Relationship between mental health indicators and overall impact.
- Potential relationship between social media usage and academic performance.
* 
### How to Run
