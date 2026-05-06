# 🌸 Iris Data Visualization Project

## 📌 Problem Statement
The Iris dataset is a classic dataset in data science that contains measurements of different flower species.  
The challenge is to analyze and visualize this dataset to uncover patterns, relationships, and key distinguishing features among the species.

---

## 🎯 Objective
- Understand the distribution of features in the dataset  
- Compare characteristics across different species  
- Identify the most important features for classification  
- Present insights using clear and visually appealing charts  

---

## 🛠️ Tools & Technologies
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## 📊 Visualizations Created

This project includes the following visualizations:

### 1. Bar Chart
Displays the distribution of each species in the dataset.

### 2. Histogram
Shows the distribution of individual features such as:
- Sepal Length  
- Sepal Width  
- Petal Length  
- Petal Width  

### 3. Scatter Plot
Illustrates the relationship between petal length and petal width, highlighting species separation.

### 4. Pairplot
Provides a comprehensive comparison of all feature combinations, revealing deeper patterns.

All generated visualizations are saved in the `outputs/` folder.

---

## 🔍 Key Insights

- The dataset is perfectly balanced across all three species  
- Petal length and petal width are the most significant features for distinguishing species  
- Setosa is clearly separable from the other two species  
- Versicolor and Virginica show partial overlap  
- Sepal features are less effective for classification  

---

## 📁 Project Structure

iris-visualization-project/
│
├── data/
│ └── IRIS.csv
│
├── notebook/
│ └── iris_visualization.ipynb
│
├── outputs/
│ ├── bar_chart.png
│ ├── histogram.png
│ ├── scatter_plot.png
│ └── pairplot.png
│
├── README.md
└── requirements.txt


---

## 🚀 How to Run the Project

1. Clone the repository  
2. Navigate to the project folder  
3. Install required libraries using: 
   pip install -r requirements.txt
4. Open the Jupyter Notebook  
5. Run all cells to reproduce the results  

---

## ⚙️ Approach

1. Data Loading and Cleaning  
   - Loaded dataset using Pandas  
   - Checked for missing values  
   - Removed duplicates  

2. Data Visualization  
   - Bar Chart → Species distribution  
   - Histogram → Feature distribution  
   - Scatter Plot → Feature relationships  
   - Pairplot → Multi-feature comparison  

3. Styling  
   - Applied custom color palettes  
   - Improved readability and layout  
    
---

## 📦 Dataset Details

- Dataset: Iris Flower Dataset  
- Total Records: 150  
- Features:
  - Sepal Length  
  - Sepal Width  
  - Petal Length  
  - Petal Width  
- Target Variable:
  - Species (Setosa, Versicolor, Virginica)  

Source: https://www.kaggle.com/datasets/arshid/iris-flower-dataset

---

## 💡 Conclusion

This project demonstrates how effective data visualization can transform raw data into meaningful insights.  
By focusing on the most relevant features, we can simplify complex problems and prepare data for machine learning models.

---

## 👤 Author

Mohamed Fazel