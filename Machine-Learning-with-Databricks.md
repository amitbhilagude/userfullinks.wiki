1. Data Ingestion
2. Data Explorations
      1. For quick insight of data and check the data quality
      2. use of data frame summery method or summarize function
      3. use of dbutil.data.summerize. which give visual
      4. display method allow to show visualtion and data profile
3. Data Preparation and Feature Engineering
   1. Feature extraction: Transforming Raw Data for Enhanced modelling
   2. Reduce dimensions for improve performance
   3. Common steps
      1. Dropping column or row when there is missing or irreverent data
      2. Reduce data set size for faster training times
   4. Splitting data
      1. Used for training and testing data
      2. Avoiding overfitting
      3. Hyperparameter tunning
      4. Prventing data leakage
   5. Sampling methods
      1. Used for selecting subset of data for training, validation, testing and influencing the performanance
      2. Types are
         1. Random Sampling: Pick random dataset with differnt combinations
         2. Startified Sampling: Pick dataset with well balanced in % of combination
         3. Cluster sampling: Multiple group where each group has similar data
   5. Data imputation
      1. Having missing data will not diverse dataset in predication. If perticular column or row missing 60-70% values you drop the columns for rest scnerios will have fill that value. There are multiple algorithm take decision what could be value for those data.
   6. Encoding
       1. model requies nuerical input and categorical variable need to be encoded.
   7. Data Standardization
       1. Creation of consistent format of data
   8. Possible for pipelines
       1. Data Imputation and encoding pipeline
       2. Feature engineering pipelines
   9. Feature store
       1. Delta table in unity catalog with primary key.
       2. It allows to reuse the feature for multiple models
4. Machine Learning Model
   1. Model Development and ML Flow
   2. Evaluation Metric process
      1. Split models into 80-20% split to start with. Give training set input to model and predict from model outcome and compare it with test set
      2. There are many metrics used as Evaluator. Below categorized into Precision, Recall or F1
         1. R-Squared
         2. Root Mean Squared Error (RMSE)
         3. Mean Absolute Percentage Error (MAPE)
         4. F1 Score
   3. Machine learning types
       1. Supervising
           1. Regression : Predicting continuous output. Predict sales, predicate number of viewers, advisor increase
           2. Classification: Predict categories output like yes, no image classification e.g. dog or cat
           3. Forcasting: Predict future value based on historical data e.g. Azure budget 
       2. Supervising
   4. Machine Learning Lifecycle
       1. Business Problem -> Success Criteria -> Data Collection -> Feature Engineering -> Model training -> Model Evaluations -> Model deployment -> Model Monitoring  -> It may circle back to feature engineering to start the retraining
   5. ML Flow
      1. Built by databricks. 
      2. Components
         1. Tracking server
            1. Record experiment parameters
            2. Log Metrics
            3. Arifacts
            4. Models
         2. Projects
         3. Models
         4. Model Registry
      3. ML Concepts
         1. Experiment : organization Unit to run multiple experiments
         2. Run : Execution data scientist code
         3. Metadata / Artifacts : Parame,metrics, tags
  
  
 
