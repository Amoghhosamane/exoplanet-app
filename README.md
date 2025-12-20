Exoplanet Explorer – Hackathon Project
=====================================

This project was developed as part of a NASA-themed hackathon to explore and
analyze exoplanet data using machine learning and a web-based application.
The goal is to make complex astronomical datasets easier to understand through
data processing, prediction, and visualization.

--------------------------------------------------

Project Description
-------------------

Exoplanet Explorer is a full-stack application that allows users to work with
exoplanet datasets and gain insights using machine learning models. The backend
handles data preprocessing, model training, prediction, and explainability,
while the frontend provides a simple interface for interaction.

The project focuses not only on prediction accuracy but also on understanding
how the model arrives at its predictions.

--------------------------------------------------

Key Features
------------

- Exoplanet data processing and analysis
- Machine learning-based predictions
- Model explainability using feature importance
- Data visualization for interpretation
- REST API-based backend architecture

--------------------------------------------------

Machine Learning Details
------------------------

- Data preprocessing using Pandas and NumPy
- Model development using Scikit-learn and LightGBM
- Model saving and loading using Joblib
- Model interpretability using SHAP
- Visualization using Matplotlib and Seaborn

--------------------------------------------------

Technology Stack
----------------

Backend:
- Flask
- Flask-CORS
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- SHAP
- Joblib
- Matplotlib
- Seaborn
- Gunicorn

Frontend:
- React
- JavaScript
- HTML
- CSS

--------------------------------------------------

Project Structure
-----------------

exoplanet-app/
├── backend/      Flask API, ML models, data processing
├── frontend/     React-based user interface
└── README.md     Project documentation

--------------------------------------------------

How to Run the Project
---------------------

Backend:
cd backend
pip install -r requirements.txt
python app.py

Frontend:
cd frontend
npm install
npm start

--------------------------------------------------

Purpose of the Project
----------------------

This project was built as a hackathon solution with a focus on learning and
practical implementation. It demonstrates how machine learning and web
technologies can be applied to space science datasets with an emphasis on
clarity and interpretability.

--------------------------------------------------

Author
------

Amogh Hosamane
