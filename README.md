## Customber Churn prediction Model BY ANN

# ANN-Based Customer Churn Prediction

## About the Project
This project uses an Artificial Neural Network (ANN) to predict whether a bank customer is likely to leave the bank or continue using its services.

## Technologies Used
- Python
- Pandas & NumPy
- Scikit-learn
- TensorFlow & Keras
- TensorBoard

## Model Architecture
- Input Layer: Customer Features
- Hidden Layer 1: 64 Neurons
- Hidden Layer 2: 32 Neurons
- Output Layer: 1 Neuron (Binary Classification)

## Features
- Data preprocessing and feature encoding
- Feature scaling using StandardScaler
- ANN model training and validation
- Adam Optimizer and Binary Crossentropy Loss
- Early Stopping to reduce overfitting
- TensorBoard for training visualization
- Saved model and preprocessing objects
- Customer churn prediction on new input data

## Project Structure
- `codefile.ipynb` – Model training
- `prediction.ipynb` – Customer churn prediction
- `model.h5` – Trained ANN model
- `label_encoder_gender.pkl` – Gender encoder
- `onehotencoder_geo.pkl` – Geography encoder
- `scaler.pkl` – Feature scaler
- `requirements.txt` – Dependencies

## How to Run
1. Install dependencies using `pip install -r requirements.txt`
2. Run `codefile.ipynb` to train the model.
3. Run `prediction.ipynb` to predict customer churn.

## Streamlit Web Application

A user-friendly web interface built using Streamlit to predict customer churn based on customer details.

- Interactive customer input form
- Churn probability prediction
- Predict whether a customer is likely to leave the bank
- Integration with the trained ANN model and preprocessing objects

## How to Run

```bash
pip install -r requirements.txt
streamlit run app.py
```



