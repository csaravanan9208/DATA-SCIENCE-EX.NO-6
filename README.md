# Exp. No. - 6

# Aim :
  To Perform Data Visualization using seaborn python library for the given datas.

# Explanation :
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm :
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output :
LINE PLOT:
```
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
df=pd.read_csv("titanic_dataset.csv")
df.head()
x=[1,2,3,4,5]
y=[3,6,2,7,1]
sns.lineplot(x=x,y=y)
plt.title('Line Plot')
```
<img width="650" height="568" alt="image" src="https://github.com/user-attachments/assets/fb1f3e8f-b660-4302-bcd8-f5d197c475b6" />

MULTI-LINE PLOT:
```
x=[1,2,3,4,5]
y1=[3,5,2,6,1]
y2=[1,6,4,3,8]
y3=[5,2,7,1,4]
sns.lineplot(x=x,y=y1)
sns.lineplot(x=x,y=y2)
sns.lineplot(x=x,y=y3)
plt.title('Multi Line Plot')
```
<img width="1026" height="580" alt="image" src="https://github.com/user-attachments/assets/0ec0ce63-06a0-400a-8b7e-f7b97616b24d" />

BAR CHART:
```
plt.figure(figsize=(8,5))
sns.barplot(x='Embarked',y='Fare',data=df,palette='rainbow')
plt.title("Fare Of Passenger By Embarked Town")
```
<img width="1227" height="596" alt="image" src="https://github.com/user-attachments/assets/39b0274b-8904-4c17-b5a9-ef7c4e6f1146" />


SCATTER PLOT:
```
sns.scatterplot(x="Age", y="Fare", data=df)
plt.title('Scatterplot of Age vs Fare')
plt.show()
```

<img width="1084" height="569" alt="image" src="https://github.com/user-attachments/assets/9b403d20-cf5a-48a5-8173-50213c4d4e9f" />

BUBBLE CHART:
```
sns.scatterplot(x="Age", y="Fare", size="Pclass", data=df, sizes=(30, 200))
plt.title('Bubble Chart of Age vs Fare, Size by Passenger Class')
plt.show()
```

<img width="1059" height="581" alt="image" src="https://github.com/user-attachments/assets/b5a566c8-2a23-4594-ae43-067157bcb0b7" />

HISTOGRAM:
```
sns.histplot(data=df,x="Pclass",hue="Survived",kde=True)
```

<img width="1002" height="567" alt="image" src="https://github.com/user-attachments/assets/e32fc7b3-13e8-4dec-94d0-318f1a8eac44" />

BOX PLOT:
```
sns.boxplot(x='Pclass',y='Age',data=df,palette='rainbow')
plt.title("Age By Passenger Class")
```

<img width="968" height="566" alt="image" src="https://github.com/user-attachments/assets/671be970-0fda-4d0f-99ec-0eeb00ae464c" />

VIOLIN PLOT:
```
sns.violinplot(x="Pclass", y="Fare", data=df)
plt.title('Violin Plot of Fare by Passenger Class')
plt.show()
```

<img width="1152" height="571" alt="image" src="https://github.com/user-attachments/assets/b40e3234-7976-4b71-97c3-4af1643bf040" />

DENSITY PLOT:
```
sns.kdeplot(data=df['Age'], shade=True)
plt.title('Density Plot of Passenger Ages')
plt.show()
```

<img width="1118" height="559" alt="image" src="https://github.com/user-attachments/assets/2aea8449-cd3e-4509-886f-47c3a502d6e2" />

HEATMAP:
```
numeric_df = df.select_dtypes(include=['float64', 'int64'])
corr_matrix = numeric_df.corr()
sns.heatmap(corr_matrix, annot=True, cmap='coolwarm')
plt.title('Heatmap of Titanic Dataset')
plt.show()
```


<img width="1002" height="602" alt="image" src="https://github.com/user-attachments/assets/072621d4-9a55-4a52-9cf4-c35d20d4c133" />




# Result :
Thus,The Data Visualization using seaborn python library for the given data is implemented successfully.

