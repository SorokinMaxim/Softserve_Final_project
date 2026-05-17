# Streamlit Machine Learning Task

This is an introduction to creating a Streamlit web app to visualize, predict and train a machine learning model. This project will involve a linear regression model to be built, along with an interactive Web interface to make predictions and display the results.

## Project Structure

```
Final_Project/
├── app.py              # Streamlit web application
├── model.py            # Linear regression model training
├── requirements.txt    # Python dependencies
└── README.md           # Description and launch instructions
```

## Files Overview

### `app.py`
The main Streamlit web application that provides:
- Interactive user interface for model predictions
- Slider input for feature values from -3.0 to 3.0 range
- Real-time prediction display
- Visualization comparing actual vs predicted values
- Functions:
  - `load_and_predict()`: Loads trained model and makes predictions
  - `create_streamlit_app()`: Main app interface
  - `visualize_difference()`: Creates comparison plots

### `model.py`
Contains machine learning model training and data management:
- Generates artificial regression dataset
- Trains linear regression model
- Evaluates model performance
- Saves model and datasets for later use
- Functions:
  - `train_regression_model()`: Trains the ML model
  - `save_regression_model()`: Serializes model to file
  - `evaluate_regression_model()`: Calculates model performance
  - `save_initial_datasets()`: Saves training data

### `requirements.txt`
Lists all Python package dependencies:
- `streamlit`: Web application framework
- `scikit-learn`: Machine learning library
- `numpy`: Numerical computing
- `matplotlib`: Data visualization
- `joblib`: Model serialization
- `pandas`: Data manipulation

## Setup Instructions

### 1. Create Python Virtual Environment

```bash
# Create virtual environment with this command:
python -m venv streamlit-env

# Activate virtual environment
# On macOS/Linux:
source streamlit-env/bin/activate
# On Windows:
streamlit-env\Scripts\activate
```

### 2. Install Dependencies

```bash
# Install requirements.txt, then use this command to install dependencies
pip install -r requirements.txt
```

### 3. Train the Model (First Time Setup)

Before running the Streamlit app, you need to train and save the model:

```bash
python model.py or py model.py
```

This will:
- Generate synthetic regression data
- Train a linear regression model
- Evaluate model performance
- Save the trained model as `linear_regression_model.joblib`
- Save datasets as `X.joblib` and `y.joblib`

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

The application will open in your default web browser, at `http://localhost:8501`.
