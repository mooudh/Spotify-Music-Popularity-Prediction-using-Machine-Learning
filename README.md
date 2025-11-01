# Spotify Music Popularity Prediction

A machine learning project that compares different algorithms to predict the popularity of Spotify songs. This project evaluates three main models: Linear Regression, Decision Tree, and Random Forest classifiers to determine which performs best at predicting song popularity.

## 📋 Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Models Evaluated](#models-evaluated)
- [Results](#results)
- [Key Findings](#key-findings)
- [Requirements](#requirements)
- [Usage](#usage)
- [Project Structure](#project-structure)

## 🎯 Overview

This project analyzes Spotify music data to predict song popularity using various machine learning algorithms. The project initially attempts regression-based approaches but ultimately employs classification methods to categorize songs into three popularity levels: unpopular, medium, and popular.

## 🎯 Objectives

The main goal of this project is to:
1. Compare different machine learning models for predicting Spotify song popularity
2. Evaluate model performance using both regression and classification approaches
3. Identify the most important features that contribute to song popularity
4. Determine the best-performing model based on accuracy and computational efficiency

## 📊 Dataset

- **Source**: Kaggle dataset
- **Original Size**: Over 1 million rows and 17 columns
- **Features**: Numerical values representing musical qualities such as:
  - Loudness
  - Instrumentalness
  - Danceability
  - Liveness
  - Energy
  - Acousticness
  - Duration
  - And other audio features

- **Target Variable**: Popularity score (0-100 scale)
- **Preprocessing**:
  - Removed songs with zero popularity scores
  - Dropped non-numerical features (track_id, genre)
  - Created classification labels from popularity scores

### Data Distribution

The popularity scores show a heavily skewed distribution:
- **Mean and Median**: Both in the 20s
- **IQR**: Extends to 41
- Most songs have low popularity scores, with scores tapering off at higher values

## 🔬 Methodology

### 1. Data Exploration
- Examined the distribution of the target variable (popularity)
- Analyzed statistical moments (mean, median, quartiles)
- Created correlation heatmaps to understand feature relationships
- Identified that most features have weak correlations with popularity

### 2. Regression Approach (Initial)
- Attempted Linear Regression to predict exact popularity scores
- Used R² score and custom loss function for evaluation
- Results showed poor performance (R² = 0.166)

### 3. Classification Approach (Final)
- Converted popularity scores into three classes:
  - **Unpopular**: 0-50
  - **Medium**: 51-74
  - **Popular**: 75-100
- Handled class imbalance by stratified train-test splitting
- Separated data by class before splitting to ensure balanced representation

### 4. Model Training
- Used stratified train-test splits to maintain class distribution
- Split training data further into train/validation sets (75/25)
- Timed model execution to evaluate computational requirements

## 🤖 Models Evaluated

### 1. Linear Regression
- **Type**: Regression model
- **Performance**: R² Score = 0.166 (16.6%)
- **Execution Time**: ~0.76 seconds
- **Verdict**: Poor performance, unable to accurately predict popularity scores

### 2. Decision Tree Classifier
- **Type**: Classification model
- **Parameters**: max_depth=20
- **Performance**: Accuracy = 94.81%
- **Execution Time**: ~28.6 seconds
- **Verdict**: Good accuracy but moderate computational time

### 3. Random Forest Classifier
- **Type**: Ensemble classification model
- **Parameters**: n_estimators=100
- **Performance**: Accuracy = 95.34%
- **Execution Time**: ~10 minutes 20 seconds
- **Verdict**: Best accuracy but highest computational cost

## 📈 Results

| Model | Approach | Metric | Score | Time |
|-------|----------|--------|-------|------|
| Linear Regression | Regression | R² Score | 0.166 | 0.76s |
| Decision Tree | Classification | Accuracy | 94.81% | 28.6s |
| Random Forest | Classification | Accuracy | **95.34%** | 10m 20s |

### Feature Importance (Random Forest)

According to the Random Forest model, the most important features for predicting popularity are:

1. **Duration** - Most important feature
2. **Loudness** - Second most important
3. **Danceability** - Third most important
4. Other audio features follow in descending order of importance

*Note: The high importance of duration suggests that popular songs tend to have similar durations, and very long songs might hinder repeat listens.*

## 🔍 Key Findings

1. **Correlation Analysis**:
   - Most features show weak correlations with popularity
   - Energy, loudness, and danceability are strongly correlated with each other
   - Acousticness is naturally opposed to loudness and energy

2. **Model Comparison**:
   - Regression models performed poorly on this task
   - Classification approach yielded much better results
   - Random Forest achieved the highest accuracy (95.34%)
   - Decision Tree offers a good balance between accuracy and speed

3. **Data Characteristics**:
   - Highly imbalanced classes (most songs are unpopular)
   - Distribution heavily skewed toward low popularity scores
   - Stratified sampling was essential for model performance

4. **Trade-offs**:
   - Random Forest: Best accuracy but longest training time (~10 minutes)
   - Decision Tree: Slightly lower accuracy but much faster (~29 seconds)
   - Linear Regression: Fastest but inadequate for this problem

## 📦 Requirements

### Python Libraries

```python
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyter
```

### Data File

- `spotify_data.csv` - The Spotify dataset file (required in the same directory as the notebook)

### Installation

**Option 1: Using requirements.txt (Recommended)**

```bash
pip install -r requirements.txt
```

**Option 2: Manual Installation**

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

## 💻 Usage

1. **Ensure the dataset file is present**:
   - Place `spotify_data.csv` in the same directory as the notebook

2. **Open the Jupyter Notebook**:
   ```bash
   jupyter notebook spotify.ipynb
   ```

3. **Run all cells**:
   - Execute cells sequentially to reproduce the analysis
   - Note: Random Forest training may take approximately 10 minutes

4. **Customize Parameters** (optional):
   - Adjust `max_depth` for Decision Tree
   - Modify `n_estimators` for Random Forest
   - Change train-test split ratios if desired

## 📁 Project Structure

```
.
├── spotify.ipynb          # Main Jupyter notebook with analysis
├── spotify_data.csv       # Dataset file (not included, must be obtained)
├── requirements.txt       # Python package dependencies
└── README.md              # This file
```

## 📝 Notes

- The original dataset contained over 1 million rows; preprocessing steps reduced this
- Zero popularity scores were removed during data cleaning
- Categorical features (track_id, genre) were dropped for regression models
- Popularity column was removed from training features in classification models to prevent data leakage
- Random state (25) was set throughout for reproducibility

## 🎓 Conclusion

The **Random Forest Classifier** emerged as the best-performing model with 95.34% accuracy, making it the recommended choice for predicting Spotify song popularity when computational time is not a constraint. For scenarios requiring faster predictions, the Decision Tree Classifier provides a reasonable alternative with 94.81% accuracy in significantly less time.

---

**Note**: This project was developed for educational purposes to compare machine learning algorithms on a real-world dataset. Results may vary depending on the specific dataset version and random state seeds used.

