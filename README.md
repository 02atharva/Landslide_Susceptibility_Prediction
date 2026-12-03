Landslide Susceptibility Prediction
About the Project
I developed this project to study how machine learning can be used to identify landslide-susceptible areas from terrain and environmental data.

The dataset contains location information and different features related to the land, such as slope, elevation, distance from rivers, flow accumulation, vegetation index, rainfall and land-use/land-cover information. Using these features, I trained classification models to predict the class column.

This is a supervised machine learning project because the dataset already contains class labels.
What I Used in the Project
- Python for the implementation
- Pandas and NumPy for loading and working with the data
- Matplotlib and Seaborn for data inspection and visualizations
- Scikit-learn for splitting the data, training models and evaluating predictions
- Databricks as the development environment
Dataset
The notebook uses the landslide_modelling_dataset_12409.csv dataset.
- Number of records: 12,409
- Number of columns in the original dataset: 30
- Target column: class
- Class 0: 5,878 records (47.37%)
- Class 1: 6,531 records (52.63%)
The dataset includes coordinates (latitude and longitude), terrain and environmental variables, and land-use/land-cover columns. It also contains fields related to landslide inventory matching.

In the notebook, I checked the dataset shape, column information, summary statistics, missing values, duplicate rows and the distribution of the target classes.
Missing values
The initial missing-value check showed:
- nearest_inventory_sno: 5,878 missing values
- match_dist_m: 5,878 missing values
- All other columns: no missing values
There were no duplicate rows. The two columns with missing values, along with n_samples_at_coord, were not included in the model features.
Steps I Followed
1. Loading and understanding the data
I loaded the CSV into a Pandas DataFrame and used head(), shape, info() and describe() to understand the records, columns and values.
2. Checking the target column
I checked the distribution of class to understand how many records belonged to each class. The two classes are fairly close in size.
3. Selecting features
I selected 18 input features for model training:
- Terrain and environmental features: Slope_z, Elevation_z, Dist_River_z, FlowAccumulation_z, NDVI_z and Rainfall_z
- Aspect features: aspect_sin and aspect_cos
- Land-use/land-cover features: LULC_10 through LULC_100
I converted aspect_deg into sine and cosine features using NumPy. This represents the circular nature of direction, where angles near 0° and 360° are close to each other.

The target variable is class.
4. Splitting the data
Instead of using a simple random train-test split, I used GroupShuffleSplit with groups created from latitude and longitude rounded to four decimal places.

This was done to keep records with the same rounded location together, rather than allowing those locations to appear in both training and testing data.
- Training records: 9,291
- Testing records: 3,118
- Test size: 25%
- Random state: 42
I also checked the groups after splitting. The notebook showed zero shared location groups between the training and testing sets.
5. Training machine learning models
I trained and tested three classification algorithms:
1. Logistic Regression — used as a baseline classification model.
2. Decision Tree Classifier — used to learn decision rules from the selected features.
3. Random Forest Classifier — used an ensemble of 100 decision trees.
6. Evaluating the models
I evaluated the predictions using accuracy, precision, recall, F1-score and confusion matrices. I also generated classification reports to check the performance of both classes.

For Random Forest, I additionally calculated the ROC-AUC score and plotted feature importance.
Model Results
The accuracy values from my notebook are:
Model	Accuracy
Logistic Regression	75.59%
Decision Tree	74.76%
Random Forest	82.42%


Random Forest gave the highest accuracy among the three models in this experiment.

Its additional evaluation results were:
- Precision for class 1: 0.82
- Recall for class 1: 0.85
- F1-score for class 1: 0.84
- ROC-AUC: 0.9032
The Random Forest confusion matrix was:
	Predicted 0	Predicted 1
Actual 0	1,168	299
Actual 1	249	1,402


These are the results from the current notebook run and test split. They may change if the data, features, split or model settings are changed.
What I Found
In this run, Random Forest performed better than Logistic Regression and Decision Tree based on test accuracy. Its classification report also shows a class 1 F1-score of 0.84.

I also checked feature importance from the trained Random Forest model to see which of the selected input features contributed most to its predictions. The feature-importance chart is available in the notebook.
How to Run the Project
The notebook was developed in Databricks. To run it locally:
1. Clone or download this repository.
2. Install the libraries listed in requirements.txt.
3. Open the notebook using Jupyter Notebook or JupyterLab.
4. Update the CSV file path in the first data-loading cell to the location of the dataset on your computer.
5. Run the notebook cells in order.
For example, if the CSV is inside a dataset folder, the loading line can be changed to:
df = pd.read_csv("dataset/landslide_modelling_dataset_12409.csv")
Repository Files
Landslide_Susceptibility_Prediction/
│
├── Landslide_Susceptibility_Prediction.ipynb
├── landslide_modelling_dataset_12409.csv
├── README.md
└── requirements.txt
The CSV filename above should match the actual filename uploaded to this repository.
Conclusion
Through this project, I worked on a complete supervised classification workflow, from understanding the dataset and selecting features to training models and evaluating their results.

Among the three models I tested, Random Forest achieved the best test accuracy of 82.42% and a ROC-AUC score of 0.9032. This made it the strongest model in my current experiment.

This project is for academic learning and experimentation. The predictions are not a replacement for field surveys, geological expertise or official landslide hazard assessments.
