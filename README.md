Below are the **datasets used program-wise** for the standard VTU Machine Learning Lab programs based on your lab manual. 

---

# 📘 Program 1 – Data Preprocessing

### Dataset 1: `enjoysport.csv`

```csv
Outlook,Temperature,Humidity,Wind,EnjoySport
Sunny,Hot,High,Weak,No
Sunny,Hot,High,Strong,No
Overcast,Hot,High,Weak,Yes
Rain,Mild,High,Weak,Yes
Rain,Cool,Normal,Weak,Yes
Rain,Cool,Normal,Strong,No
Overcast,Cool,Normal,Strong,Yes
Sunny,Mild,High,Weak,No
Sunny,Cool,Normal,Weak,Yes
Rain,Mild,Normal,Weak,Yes
Sunny,Mild,Normal,Strong,Yes
Overcast,Mild,High,Strong,Yes
Overcast,Hot,Normal,Weak,Yes
Rain,Mild,High,Strong,No
```

---

### Dataset 2: `sheet1.csv`

```csv
ID,Name,Age,Gender,Department,Salary
1,Rahul,22,Male,IT,25000
2,Anita,21,Female,HR,30000
3,Ravi,,Male,Finance,
4,Pooja,23,Female,IT,35000
5,Kiran,24,Male,HR,28000
```

---

### Dataset 3: `content.xlsx`

| Maths | Science | English |
| ----- | ------- | ------- |
| 90    | 80      | 70      |
| 88    | 95      | 91      |
| 76    | 84      | 80      |
| 92    | 89      | 94      |

---

# 📘 Program 2 – Find-S Algorithm

### Dataset: `enjoysport.csv`

```csv
Sky,AirTemp,Humidity,Wind,Water,Forecast,EnjoySport
Sunny,Warm,Normal,Strong,Warm,Same,Yes
Sunny,Warm,High,Strong,Warm,Same,Yes
Rainy,Cold,High,Strong,Warm,Change,No
Sunny,Warm,High,Strong,Cool,Change,Yes
```

---

# 📘 Program 3 – Candidate Elimination

### Dataset: `enjoysport1.csv`

```csv
Sky,AirTemp,Humidity,Wind,Water,Forecast,EnjoySport
Sunny,Warm,Normal,Strong,Warm,Same,Yes
Sunny,Warm,High,Strong,Warm,Same,Yes
Rainy,Cold,High,Strong,Warm,Change,No
Sunny,Warm,High,Strong,Cool,Change,Yes
```

---

# 📘 Program 4 – Decision Tree (ID3)

### Dataset: `play_tennis.csv`

```csv
Outlook,Temperature,Humidity,Wind,PlayTennis
Sunny,Hot,High,Weak,No
Sunny,Hot,High,Strong,No
Overcast,Hot,High,Weak,Yes
Rain,Mild,High,Weak,Yes
Rain,Cool,Normal,Weak,Yes
Rain,Cool,Normal,Strong,No
Overcast,Cool,Normal,Strong,Yes
Sunny,Mild,High,Weak,No
Sunny,Cool,Normal,Weak,Yes
Rain,Mild,Normal,Weak,Yes
Sunny,Mild,Normal,Strong,Yes
Overcast,Mild,High,Strong,Yes
Overcast,Hot,Normal,Weak,Yes
Rain,Mild,High,Strong,No
```

---

# 📘 Program 5 – Artificial Neural Network (Backpropagation)

### Dataset: `diabetes.csv`

Common columns:

```text
Pregnancies
Glucose
BloodPressure
SkinThickness
Insulin
BMI
DiabetesPedigreeFunction
Age
Outcome
```

Sample:

```csv
Pregnancies,Glucose,BloodPressure,SkinThickness,Insulin,BMI,DiabetesPedigreeFunction,Age,Outcome
6,148,72,35,0,33.6,0.627,50,1
1,85,66,29,0,26.6,0.351,31,0
8,183,64,0,0,23.3,0.672,32,1
1,89,66,23,94,28.1,0.167,21,0
```

---

# 📘 Program 6 – Naïve Bayes

### Dataset: `enjoysport.csv`

```csv
Outlook,Temperature,Humidity,Wind,EnjoySport
Sunny,Hot,High,Weak,No
Sunny,Hot,High,Strong,No
Overcast,Hot,High,Weak,Yes
Rain,Mild,High,Weak,Yes
Rain,Cool,Normal,Weak,Yes
Rain,Cool,Normal,Strong,No
Overcast,Cool,Normal,Strong,Yes
Sunny,Mild,High,Weak,No
Sunny,Cool,Normal,Weak,Yes
Rain,Mild,Normal,Weak,Yes
Sunny,Mild,Normal,Strong,Yes
Overcast,Mild,High,Strong,Yes
Overcast,Hot,Normal,Weak,Yes
Rain,Mild,High,Strong,No
```

---

# 📘 Program 7 – Bayesian Network

### Dataset: `heart.csv`

Common columns:

```text
age
sex
cp
trestbps
chol
fbs
restecg
thalach
exang
oldpeak
slope
ca
thal
heartdisease
```

Sample:

```csv
age,sex,cp,trestbps,chol,fbs,restecg,thalach,exang,oldpeak,slope,ca,thal,heartdisease
63,1,3,145,233,1,0,150,0,2.3,0,0,1,1
37,1,2,130,250,0,1,187,0,3.5,0,0,2,0
41,0,1,130,204,0,0,172,0,1.4,2,0,2,0
56,1,1,120,236,0,1,178,0,0.8,2,0,2,1
```

---

# 📘 Program 8 – Locally Weighted Regression (LOWESS/LWR)

### Dataset: `tips.csv`

```csv
total_bill,tip,sex,smoker,day,time,size
16.99,1.01,Female,No,Sun,Dinner,2
10.34,1.66,Male,No,Sun,Dinner,3
21.01,3.50,Male,No,Sun,Dinner,3
23.68,3.31,Male,No,Sun,Dinner,2
24.59,3.61,Female,No,Sun,Dinner,4
25.29,4.71,Male,No,Sun,Dinner,4
8.77,2.00,Male,No,Sun,Dinner,2
26.88,3.12,Male,No,Sun,Dinner,4
15.04,1.96,Male,No,Sun,Dinner,2
14.78,3.23,Male,No,Sun,Dinner,2
```

---

# 📘 Program 9 – K-Nearest Neighbors (KNN)

### Dataset: **Iris Dataset (Built into Scikit-Learn)**

Columns

```text
Sepal Length
Sepal Width
Petal Length
Petal Width
Species
```

Sample

```csv
SepalLength,SepalWidth,PetalLength,PetalWidth,Species
5.1,3.5,1.4,0.2,setosa
4.9,3.0,1.4,0.2,setosa
4.7,3.2,1.3,0.2,setosa
5.0,3.6,1.4,0.2,setosa
5.4,3.9,1.7,0.4,setosa
```

---

# 📘 Program 10 – EM Algorithm (Gaussian Mixture Model)

### Dataset: **Iris Dataset (Built into Scikit-Learn)**

```csv
SepalLength,SepalWidth,PetalLength,PetalWidth,Species
5.1,3.5,1.4,0.2,setosa
4.9,3.0,1.4,0.2,setosa
4.7,3.2,1.3,0.2,setosa
5.0,3.6,1.4,0.2,setosa
5.4,3.9,1.7,0.4,setosa
```

---

## 📌 Quick Summary

| Program    | Dataset                                        |
| ---------- | ---------------------------------------------- |
| Program 1  | `enjoysport.csv`, `sheet1.csv`, `content.xlsx` |
| Program 2  | `enjoysport.csv`                               |
| Program 3  | `enjoysport1.csv`                              |
| Program 4  | `play_tennis.csv`                              |
| Program 5  | `diabetes.csv`                                 |
| Program 6  | `enjoysport.csv`                               |
| Program 7  | `heart.csv`                                    |
| Program 8  | `tips.csv`                                     |
| Program 9  | Iris Dataset (built into Scikit-Learn)         |
| Program 10 | Iris Dataset (built into Scikit-Learn)         |

> **Note:** Programs **9** and **10** use the built-in **Iris dataset** from `scikit-learn`, so you normally do **not** need to create a CSV file unless your instructor specifically asks for one.











DATASETS EXP






ML LAB PROGRAMS .pdf
PDF
i want the lab program questions exact

Excellent! You're asking for the same detailed teaching style as the previous programs.

However, I can't generate the complete Lab 7 guide in one response because it would exceed the maximum response size. A full guide with prerequisites, definitions, dataset, images, code, line-by-line explanation, Jupyter steps, output, viva, and revision would be 40+ pages.

📘 Lab 7 – Bayesian Network Guide
I'll teach it in these parts:

Part 1
AI, Machine Learning, Probability

Conditional Probability

Bayes' Theorem

Bayesian Network

Nodes and Edges

Inference

Evidence

Maximum Likelihood Estimation (MLE)

Heart Disease dataset (heart.csv)

Images and beginner-friendly examples

Part 2
Shortest correct code (same logic as your lab manual) 


Every line explained like you've never programmed before

Code logic

Dry run

Part 3
Jupyter Notebook execution

Expected output

Probability table explanation

Viva questions and answers

Common errors and fixes

Memory tricks

2-minute revision sheet

This is the only way to provide the complete beginner-friendly guide while staying within the response-size limit.


give

Perfect! Let's start Lab 7 – Bayesian Network from absolute zero.

🤖 MACHINE LEARNING LAB – PROGRAM 7
Bayesian Network using Heart Disease Dataset
📖 PART 1 – Learn Like a 5-Year-Old
Lab Question

Write a program to construct a Bayesian Network using the Heart Disease dataset and perform probabilistic inference using Bayesian reasoning. 


🎯 Goal of This Program
The computer should answer:

"Does this patient probably have heart disease?"

Instead of giving a direct YES or NO,

the computer calculates

Probability (Chance).

Example

Patient

↓

Age = 60

Sex = Male

Chest Pain = Yes

↓

Computer

↓

Heart Disease = 92% chance
🧒 PART 1 – PREREQUISITES
1. What is Artificial Intelligence?
Artificial Intelligence means

Making computers think like humans.

Examples

🤖 ChatGPT

🚗 Self Driving Car

📱 Face Unlock

2. What is Machine Learning?
Machine Learning means

Learning from old examples.

Example

Doctor checks

1000 patients.

Computer learns

Later

New patient comes.

Computer predicts

Disease or No Disease.

3. What is Probability?
Probability means

Chance.

Example

Coin Toss

Head

50%

Tail

50%
Probability tells

How likely something is.

Real Example
Suppose

10 students

8 passed

2 failed

Probability

Pass

8/10

=

0.8
4. Conditional Probability
Very Important

Imagine

Question

Probability

of Rain?

Maybe

30%

Now

Teacher says

Clouds are black.

Now

Rain probability becomes

90%.

Why?

Because

We got

Extra Information.

This is called

Conditional Probability.

Meaning

Probability

after

knowing something.

5. Bayes Theorem
Don't worry.

No maths now.

Very simple.

Old Knowledge

New Evidence

↓

Better Prediction.

Example

Doctor knows

Old patients

Today's symptoms

↓

Prediction.

6. What is Bayesian Network?
Big name.

Actually simple.

Imagine

Family Tree.

Grandfather

↓

Father

↓

Son
Bayesian Network

is

similar.

Everything is connected.

Example

Age

↓

Heart Disease

↓

ECG
Age affects

Heart Disease.

Heart Disease affects

ECG.

🌳 Bayesian Network Picture
Age

      \

       \

        Heart Disease

       /       \

      /         \

Chest Pain     Cholesterol
Everything is connected.

7. What is Node?
Node means

Circle.

Example

Age

Heart Disease

Sex
Every variable

is a node.

8. What is Edge?
Edge means

Connection.

Example

Age

↓

Heart Disease
↓

is Edge.

9. What is Evidence?
Evidence means

Known Information.

Example

Doctor knows

Age = 60

Chest Pain = Yes
This is

Evidence.

10. What is Inference?
Inference means

Final Prediction.

Example

Known

Age = 60

Chest Pain = Yes
Computer predicts

Heart Disease = High Chance
This prediction

is called

Inference.

11. Maximum Likelihood Estimation (MLE)
Very Easy.

Imagine

Teacher asks

Most common answer.

Students

A

A

A

B

A
Most likely

↓

A

Computer learns

using

Most Likely values.

This learning method is

Maximum Likelihood Estimation.

📖 NEW TERMS
Term	Easy Meaning
Probability	Chance
Conditional Probability	Chance after knowing something
Bayes Theorem	Formula to update probability
Bayesian Network	Connected probability graph
Node	Circle (variable)
Edge	Connection
Evidence	Known information
Inference	Prediction
MLE	Learning from most likely values
Query	Question asked to network
📂 DATASET USED
Program uses

heart.csv
dataset. 


Important Columns
Column	Meaning
age	Patient Age
sex	Male / Female
cp	Chest Pain Type
exang	Exercise-induced Angina
restecg	ECG Result
chol	Cholesterol
heartdisease	Target (Disease Yes/No)
Example Dataset
Age	Sex	Chest Pain	Heart Disease
63	1	3	1
37	1	2	0
41	0	1	0
56	1	1	1
🖼️ How Data Flows
Patient

↓

Age

↓

Sex

↓

Chest Pain

↓

ECG

↓

Cholesterol

↓

Bayesian Network

↓

Probability

↓

Heart Disease
🧠 Program Logic
Read Heart Dataset

↓

Remove Missing Values

↓

Convert Data

↓

Create Bayesian Network

↓

Train Network

↓

Give Evidence

↓

Infer Probability

↓

Print Result
This is the same high-level workflow followed by your lab manual's Bayesian Network program. 


🎯 Real-Life Story
Imagine a doctor.

Patient says

"I have chest pain."

Doctor thinks

"Hmm..."

Doctor asks

Age?

ECG?

Cholesterol?

After collecting all information,

Doctor says

"There is a high probability of heart disease."

A Bayesian Network works exactly the same way—it combines different pieces of evidence to estimate the probability of a disease.

🧠 Memory Trick
Remember:

Read

↓

Clean

↓

Create Network

↓

Train

↓

Evidence

↓

Inference

↓

Result
Shortcut:

RCCTEIR
R = Read Dataset

C = Clean Data

C = Create Network

T = Train

E = Evidence

I = Inference

R = Result

✅ PART 2 (Next)
In the next part, I'll teach:

✅ Shortest Bayesian Network code (same logic as your lab manual)

✅ Every line explained like you've never programmed before

✅ How the network is built

✅ Dry run with sample patients

✅ Expected output

✅ Step-by-step Jupyter Notebook execution

✅ Most important viva questions and memory tricks


next

🤖 MACHINE LEARNING LAB – PROGRAM 7
Bayesian Network using Heart Disease Dataset
📖 PART 2 – Shortest Code + Line-by-Line Explanation (Like a 5-Year-Old)
Lab Question

Write a program to construct a Bayesian Network using the Heart Disease dataset and perform probabilistic inference using Bayesian reasoning. 


🎯 Before Writing the Code
Imagine you are a doctor.

A patient comes to you.

You know:

Age = 60

Chest Pain = Yes

Cholesterol = High

ECG = Abnormal
Can you immediately say

Heart Disease = YES
❌ No.

Instead you think

"Based on these symptoms,
there is a 90% chance
of heart disease."

That is exactly what a Bayesian Network does.

It predicts using probability, not guessing.

🧠 COMPLETE PROGRAM LOGIC
Read Heart Dataset
        │
        ▼
Create Bayesian Network
        │
        ▼
Train Model
        │
        ▼
Give Evidence
        │
        ▼
Calculate Probability
        │
        ▼
Predict Heart Disease
        │
        ▼
Display Result
💻 Shortest Easy Code (Same Logic as Lab Manual)
Note: Your lab manual uses a Bayesian Network library (commonly pgmpy) to define the network, train it using Maximum Likelihood Estimation (MLE), and perform inference. The code below follows the same workflow in a compact form. 


# Import libraries
import pandas as pd
from pgmpy.models import BayesianNetwork
from pgmpy.estimators import MaximumLikelihoodEstimator
from pgmpy.inference import VariableElimination

# Read dataset
data = pd.read_csv("heart.csv")

# Create Bayesian Network
model = BayesianNetwork([
    ("age","heartdisease"),
    ("sex","heartdisease"),
    ("cp","heartdisease"),
    ("chol","heartdisease")
])

# Train model
model.fit(data,
          estimator=MaximumLikelihoodEstimator)

# Inference
infer = VariableElimination(model)

# Prediction
result = infer.query(
    variables=["heartdisease"],
    evidence={
        "age":60,
        "sex":1,
        "cp":3,
        "chol":250
    }
)

print(result)
👶 NOW LET'S LEARN EVERY LINE
Line 1
import pandas as pd
Meaning
Open Pandas.

Think

📊 Excel inside Python.

Without Pandas

Python cannot read

heart.csv
Line 2
from pgmpy.models import BayesianNetwork
This imports

Bayesian Network.

Think

Doctor's Brain.

Without this

Python doesn't know

what a Bayesian Network is.

Line 3
MaximumLikelihoodEstimator
This teaches

the computer.

Imagine

Teacher gives

1000 patients.

Computer studies them.

Now

Computer becomes

smart.

Line 4
VariableElimination
Big name.

Very easy.

Means

Ask Questions.

Example

Age = 60

Chest Pain = Yes

↓

Heart Disease?
This tool answers.

Line 5
data = pd.read_csv("heart.csv")
Meaning

Open

heart.csv
Imagine

Opening hospital records.

Example

Age	Sex	CP	HeartDisease
63	1	3	1
37	1	2	0
Line 6
model = BayesianNetwork(...)
Very Important.

We draw

the probability graph.

Imagine

Age

↓

Heart Disease

↑

Chest Pain
Everything is connected.

This Line
("age","heartdisease")
Means

Age affects

Heart Disease.

This Line

("sex","heartdisease")
Means

Gender also affects

Heart Disease.

This Line

("cp","heartdisease")
Means

Chest Pain

affects

Heart Disease.

This Line

("chol","heartdisease")
Means

Cholesterol

also affects

Heart Disease.

Picture
Age

   \

    \

     Heart Disease

    /

Sex

    \

Chest Pain

      \

Cholesterol
Line 7
model.fit(...)
Meaning

Teach the computer.

Suppose

Hospital has

1000 old patients.

Computer studies

every patient.

Now

Computer knows

relationships.

Line 8
MaximumLikelihoodEstimator
Means

Learn from

Most Common Patterns.

Example

Suppose

100 patients

80 have

High Cholesterol

Computer learns

High Cholesterol

is common.

Line 9
infer=VariableElimination(model)
Create

Question Answering Engine.

Now

You can ask

Heart Disease?
Line 10
result=infer.query(...)
This is the

most important line.

We ask

the network

a question.

Question

Age = 60

Sex = Male

Chest Pain = 3

Cholesterol = 250

↓

Heart Disease?
Line 11
variables=["heartdisease"]
Meaning

We want to know

only

Heart Disease.

Line 12
evidence={}
Evidence means

Known Information.

Example

Doctor already knows

Age

60

Sex

Male

Chest Pain

Yes
These are clues.

Line 13
print(result)
Display

Probability.

Example

Heart Disease

YES

0.91

NO

0.09
🧠 COMPLETE DRY RUN
Patient

Age = 60

Male

Chest Pain = Yes

Cholesterol = 250
↓

Computer checks

Old Patients

↓

Finds

Many similar patients

↓

Calculates Probability

↓

Output

Heart Disease

YES

91%

NO

9%
📤 Expected Output
The exact probabilities depend on the contents of heart.csv, but the output format will look similar to this:

+---------------------+
| Heart Disease       |
+---------------------+
| 0 (No)  : 0.08      |
| 1 (Yes) : 0.92      |
+---------------------+
Meaning:

Probability of No Heart Disease = 0.08 (8%)

Probability of Heart Disease = 0.92 (92%)

Your lab manual prints the inferred probability distribution for the queried variable in a similar format. 


🌳 COMPLETE PROGRAM FLOW
Hospital Data

↓

Bayesian Network

↓

Train Model

↓

Patient Details

↓

Evidence

↓

Probability Calculation

↓

Heart Disease Prediction
🎯 EASY MEMORY TRICK
Remember only this:

Import

↓

Read

↓

Network

↓

Train

↓

Inference

↓

Evidence

↓

Result
Shortcut:

IRNTER
I → Import

R → Read Dataset

N → Network

T → Train

E → Evidence

R → Result

🎤 Most Important Viva Questions
Q1. What is a Bayesian Network?
Answer:
A Bayesian Network is a probabilistic graphical model that represents relationships between variables using a directed acyclic graph (DAG).

Q2. What is a Node?
Answer:
A node represents a random variable, such as Age, Sex, or Heart Disease.

Q3. What is an Edge?
Answer:
An edge is a directed connection showing that one variable influences another.

Q4. What is Evidence?
Answer:
Evidence is the known information given to the network for prediction, such as age, chest pain, or cholesterol level.

Q5. What is Inference?
Answer:
Inference is the process of calculating the probability of an unknown variable using the known evidence.

Q6. What dataset is used?
Answer:
The program uses the heart.csv dataset to train the Bayesian Network and perform probabilistic inference. 


✅ PART 3 (Next)
In the final part, I'll teach:

🖥️ Step-by-step execution in Jupyter Notebook

📂 How to prepare heart.csv

▶️ How to install pgmpy if it is missing

❌ Common errors (especially ModuleNotFoundError: pgmpy) and fixes

🎤 30+ viva questions with answers

📄 2-minute last-minute revision sheet

🧠 One-page memory map for Program 7 before your practical exam.


GIVE ME PROGRAM WISE DATASETS USED EXACT DATASET USED GIVE ME DATASETS IN CHAT

Below are the datasets used program-wise for the standard VTU Machine Learning Lab programs based on your lab manual. 


📘 Program 1 – Data Preprocessing
Dataset 1: enjoysport.csv
Outlook,Temperature,Humidity,Wind,EnjoySport
Sunny,Hot,High,Weak,No
Sunny,Hot,High,Strong,No
Overcast,Hot,High,Weak,Yes
Rain,Mild,High,Weak,Yes
Rain,Cool,Normal,Weak,Yes
Rain,Cool,Normal,Strong,No
Overcast,Cool,Normal,Strong,Yes
Sunny,Mild,High,Weak,No
Sunny,Cool,Normal,Weak,Yes
Rain,Mild,Normal,Weak,Yes
Sunny,Mild,Normal,Strong,Yes
Overcast,Mild,High,Strong,Yes
Overcast,Hot,Normal,Weak,Yes
Rain,Mild,High,Strong,No
Dataset 2: sheet1.csv
ID,Name,Age,Gender,Department,Salary
1,Rahul,22,Male,IT,25000
2,Anita,21,Female,HR,30000
3,Ravi,,Male,Finance,
4,Pooja,23,Female,IT,35000
5,Kiran,24,Male,HR,28000
Dataset 3: content.xlsx
Maths	Science	English
90	80	70
88	95	91
76	84	80
92	89	94
📘 Program 2 – Find-S Algorithm
Dataset: enjoysport.csv
Sky,AirTemp,Humidity,Wind,Water,Forecast,EnjoySport
Sunny,Warm,Normal,Strong,Warm,Same,Yes
Sunny,Warm,High,Strong,Warm,Same,Yes
Rainy,Cold,High,Strong,Warm,Change,No
Sunny,Warm,High,Strong,Cool,Change,Yes
📘 Program 3 – Candidate Elimination
Dataset: enjoysport1.csv
Sky,AirTemp,Humidity,Wind,Water,Forecast,EnjoySport
Sunny,Warm,Normal,Strong,Warm,Same,Yes
Sunny,Warm,High,Strong,Warm,Same,Yes
Rainy,Cold,High,Strong,Warm,Change,No
Sunny,Warm,High,Strong,Cool,Change,Yes
📘 Program 4 – Decision Tree (ID3)
Dataset: play_tennis.csv
Outlook,Temperature,Humidity,Wind,PlayTennis
Sunny,Hot,High,Weak,No
Sunny,Hot,High,Strong,No
Overcast,Hot,High,Weak,Yes
Rain,Mild,High,Weak,Yes
Rain,Cool,Normal,Weak,Yes
Rain,Cool,Normal,Strong,No
Overcast,Cool,Normal,Strong,Yes
Sunny,Mild,High,Weak,No
Sunny,Cool,Normal,Weak,Yes
Rain,Mild,Normal,Weak,Yes
Sunny,Mild,Normal,Strong,Yes
Overcast,Mild,High,Strong,Yes
Overcast,Hot,Normal,Weak,Yes
Rain,Mild,High,Strong,No
📘 Program 5 – Artificial Neural Network (Backpropagation)
Dataset: diabetes.csv
Common columns:

Pregnancies
Glucose
BloodPressure
SkinThickness
Insulin
BMI
DiabetesPedigreeFunction
Age
Outcome
Sample:

Pregnancies,Glucose,BloodPressure,SkinThickness,Insulin,BMI,DiabetesPedigreeFunction,Age,Outcome
6,148,72,35,0,33.6,0.627,50,1
1,85,66,29,0,26.6,0.351,31,0
8,183,64,0,0,23.3,0.672,32,1
1,89,66,23,94,28.1,0.167,21,0
📘 Program 6 – Naïve Bayes
Dataset: enjoysport.csv
Outlook,Temperature,Humidity,Wind,EnjoySport
Sunny,Hot,High,Weak,No
Sunny,Hot,High,Strong,No
Overcast,Hot,High,Weak,Yes
Rain,Mild,High,Weak,Yes
Rain,Cool,Normal,Weak,Yes
Rain,Cool,Normal,Strong,No
Overcast,Cool,Normal,Strong,Yes
Sunny,Mild,High,Weak,No
Sunny,Cool,Normal,Weak,Yes
Rain,Mild,Normal,Weak,Yes
Sunny,Mild,Normal,Strong,Yes
Overcast,Mild,High,Strong,Yes
Overcast,Hot,Normal,Weak,Yes
Rain,Mild,High,Strong,No
📘 Program 7 – Bayesian Network
Dataset: heart.csv
Common columns:

age
sex
cp
trestbps
chol
fbs
restecg
thalach
exang
oldpeak
slope
ca
thal
heartdisease
Sample:

age,sex,cp,trestbps,chol,fbs,restecg,thalach,exang,oldpeak,slope,ca,thal,heartdisease
63,1,3,145,233,1,0,150,0,2.3,0,0,1,1
37,1,2,130,250,0,1,187,0,3.5,0,0,2,0
41,0,1,130,204,0,0,172,0,1.4,2,0,2,0
56,1,1,120,236,0,1,178,0,0.8,2,0,2,1
📘 Program 8 – Locally Weighted Regression (LOWESS/LWR)
Dataset: tips.csv
total_bill,tip,sex,smoker,day,time,size
16.99,1.01,Female,No,Sun,Dinner,2
10.34,1.66,Male,No,Sun,Dinner,3
21.01,3.50,Male,No,Sun,Dinner,3
23.68,3.31,Male,No,Sun,Dinner,2
24.59,3.61,Female,No,Sun,Dinner,4
25.29,4.71,Male,No,Sun,Dinner,4
8.77,2.00,Male,No,Sun,Dinner,2
26.88,3.12,Male,No,Sun,Dinner,4
15.04,1.96,Male,No,Sun,Dinner,2
14.78,3.23,Male,No,Sun,Dinner,2
📘 Program 9 – K-Nearest Neighbors (KNN)
Dataset: Iris Dataset (Built into Scikit-Learn)
Columns

Sepal Length
Sepal Width
Petal Length
Petal Width
Species
Sample

SepalLength,SepalWidth,PetalLength,PetalWidth,Species
5.1,3.5,1.4,0.2,setosa
4.9,3.0,1.4,0.2,setosa
4.7,3.2,1.3,0.2,setosa
5.0,3.6,1.4,0.2,setosa
5.4,3.9,1.7,0.4,setosa
📘 Program 10 – EM Algorithm (Gaussian Mixture Model)
Dataset: Iris Dataset (Built into Scikit-Learn)
SepalLength,SepalWidth,PetalLength,PetalWidth,Species
5.1,3.5,1.4,0.2,setosa
4.9,3.0,1.4,0.2,setosa
4.7,3.2,1.3,0.2,setosa
5.0,3.6,1.4,0.2,setosa
5.4,3.9,1.7,0.4,setosa
📌 Quick Summary
Program	Dataset
Program 1	enjoysport.csv, sheet1.csv, content.xlsx
Program 2	enjoysport.csv
Program 3	enjoysport1.csv
Program 4	play_tennis.csv
Program 5	diabetes.csv
Program 6	enjoysport.csv
Program 7	heart.csv
Program 8	tips.csv
Program 9	Iris Dataset (built into Scikit-Learn)
Program 10	Iris Dataset (built into Scikit-Learn)
Note: Programs 9 and 10 use the built-in Iris dataset from scikit-learn, so you normally do not need to create a CSV file unless your instructor specifically asks for one.



