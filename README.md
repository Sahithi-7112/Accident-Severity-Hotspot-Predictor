# 🚦 Accident Severity & Hotspot Predictor

## 📌 Project Overview
This project focuses on analyzing large-scale road accident data to identify accident-prone locations, peak accident hours, and predict accident severity based on weather conditions. The insights generated can help authorities and commuters take preventive measures to reduce accident risks.

## 📊 Dataset
The dataset consists of traffic accident records across the United States from **2016 to 2023**.  
Source: Kaggle – US Accidents Dataset  

## 🎯 Objectives
- Identify accident hotspots and high-risk locations  
- Analyze rush hours with maximum accident occurrences  
- Predict accident severity using weather and environmental conditions  

## 📈 Data Visualization
Exploratory data analysis was performed using the raw dataset.  
- Correlation heatmaps were generated to identify factors influencing accident severity  
- Various charts were created to understand data distribution and trends  
All visualizations are available in `visualization.ipynb`.

## 🧹 Data Preprocessing
- Missing values were handled using `SimpleImputer` with median strategy  
- Irrelevant columns were removed to improve prediction accuracy  
- Categorical variables were encoded into numerical values using `LabelEncoder`  
- Features were scaled using `StandardScaler`  
Preprocessing steps are implemented in `us_accident_preprocess.ipynb`.

## 📍 Accident Hotspot Detection
Accident hotspots were identified using the **DBSCAN clustering algorithm**, which detects high-density regions of accident occurrences.
- Distance between points was calculated using the Euclidean distance formula  
- An epsilon radius of **36.6 km** was considered  
The resulting clusters highlight areas such as intersections, sharp turns, and road bumps with high accident density.  
Implemented in `hotspot_prediction.ipynb`.

## ⏰ Rush Hour Analysis
Rush hours were identified using visualization techniques.
- Bar plots were generated using `matplotlib` and `seaborn`
- Accident frequency was analyzed over a 24-hour time frame  
This analysis clearly highlights peak accident hours.

## 🤖 Accident Severity Prediction
A **Multilayer Perceptron (MLP) neural network** was used to predict accident severity based on weather conditions.

**Model Configuration:**
- Hidden layers: **128 → 64 → 32 → 16**
- Activation function: ReLU
- Optimizer: Adam
- Regularization (alpha): 1e-4
- Max iterations: 250  

The model was trained on scaled and imputed data to predict accident severity levels.  
Implementation is available in `us_accident_training_based_on_weather_conditions.ipynb`.

## ⚙️ Prerequisites
- Python **3.8 or higher**
- Jupyter Notebook / JupyterLab
- Git (optional)

### Required Python Libraries
- numpy  
- pandas  
- matplotlib  
- seaborn  
- scikit-learn  
- scipy  

## 🛠️ Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/accident-severity-hotspot-predictor.git
cd accident-severity-hotspot-predictor
