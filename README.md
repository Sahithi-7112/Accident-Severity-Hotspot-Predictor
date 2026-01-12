Accident Severity & Hotspot Predictor


Project Overview
This project analyzes road accident data to identify high-risk locations and take measures to reduce accident rates. Additionally, it predicts accident severity under different weather conditions, enabling preventive actions.

Dataset
The dataset contains records of traffic accidents in the United States from 2016 to 2023. It is sourced from Kaggle: US Accidents Dataset.

Objectives
1.Detect accident hotspots and suggest measures to reduce accidents.
2.Identify rush hours with high accident probability.
3.Predict accident severity based on weather and environmental conditions.

Data Visualization
Visualizations were performed to analyze trends and correlations in the data. A correlation heatmap was generated to highlight factors most affecting accident severity, and various charts were created to understand attribute distributions. These visualizations are available in visualization.ipynb.

Data Preprocessing
Missing values were handled using Python’s SimpleImputer from the sklearn library, replacing missing entries with median values. Irrelevant columns were removed to refine the dataset, and categorical features were encoded numerically using LabelEncoder. The preprocessing steps are in us_accident_preprocess.ipynb.

Accident Hotspot Detection
Accident hotspots were identified using DBSCAN, a density-based clustering algorithm.

*eps: Neighborhood radius (36.6 km based on Earth’s radius)
*min_points: Minimum points to form a cluster
The Euclidean distance formula was used to determine distances between points. Clusters reveal areas with high accident concentration, often caused by intersections, bumps, or sharp turns. This analysis is in hotspot_prediction.ipynb.

Rush Hour Analysis
Rush hours were identified using bar plots from matplotlib and seaborn, showing accident counts over 24 hours. This helps pinpoint peak accident periods, allowing targeted interventions.

Predicting Accident Severity Based on Weather Conditions
For severity prediction, a Multilayer Perceptron (MLP) classifier is used with the following architecture:

*Hidden layers: 128 → 64 → 32 → 16 neurons
*Activation function: ReLU
*Optimizer: Adam
*Regularization (alpha): 1e-4
*Training iterations: 250
The workflow includes imputing missing values, scaling features, splitting data into train and test sets, and training the MLP model. This improved architecture provides better modeling of complex patterns in accident severity.

Future Scope
This project can be expanded by connecting IoT sensors (e.g., on-road weather sensors or traffic cameras) to the trained MLP model using a Raspberry Pi. Real-time environmental and traffic data can be fed into the model to predict accident severity dynamically, enabling proactive safety measures. Additionally, further enhancements can include:

*Real-time accident alert systems for drivers
*Integration with smart traffic management systems
*Deployment as a web or mobile application for public use
