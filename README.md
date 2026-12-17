
## Predicting Device Failures with Ensemble Models

### Background
* This is the capstone project for the Udacity Machine Learning Engineer Nanodegree. A series of ensemble models are fitted to evaluate probabilities of device failures for predictive maintenance. Resampling techniques are used to mitigate the imbalanced nature of the dataset, and model performance is continuously calibrated using confusion matrices. In the final analysis, the best-performing model achieves **90% precision** and **90% recall** on the validation dataset.

### Files
* [**Proposal.pdf**](./Proposal.pdf): Initial project workplan and methodology
* [**Report.pdf**](./Report.pdf): Final capstone report (metrics, evaluation, and conclusions)
* [**Udacity_ML_Capstone_Analysis.ipynb**](./Udacity_ML_Capstone_Analysis.ipynb): Detailed step-by-step analysis captured in a Jupyter Notebook

### Dataset
* [device_failure.csv](https://udacity-data-michlin0825.s3-ap-northeast-1.amazonaws.com/device_failure.csv)

### Software Requirements
* `conda install -c anaconda numpy pandas matplotlib seaborn scikit-learn -y`
* `conda install -c conda-forge imbalanced-learn xgboost lightgbm -y`
