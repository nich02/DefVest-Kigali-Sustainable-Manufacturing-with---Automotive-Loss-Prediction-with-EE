Automotive Cover Decision & Expected Loss Prediction
This project combines geospatial climate data from Google Earth Engine (GEE) with on-premise automotive datasets to predict the Expected Loss (USD) for vehicle coverage. By integrating daily temperature and precipitation metrics with car depreciation data, the model provides a more nuanced risk assessment for automotive insurance and valuation.

🌟 Overview
The project follows a comprehensive data science workflow:

Geospatial Data Extraction: Utilizing GEE to fetch ERA5-Land daily climate data for a specific Region of Interest (Kigali).

Data Integration: Merging satellite-derived weather data with local car depreciation datasets.

Machine Learning: Building a predictive model to estimate expected financial losses based on environmental and vehicle-specific factors.

Deployment: Outlining strategies for deploying the model via Flask or Streamlit.

🛠️ Tech Stack
Data Sources: Google Earth Engine (ERA5-Land Daily Aggregated), Kaggle (Car Depreciation Dataset).
### Methodology 

![AutoSustainabilityModel](https://github.com/user-attachments/assets/ba4cce10-4798-4c42-a0ff-151f30151184)


Environment: Google Colab / Jupyter Notebook.
🚀 Getting Started
Prerequisites
A Google Cloud Project with the Earth Engine API enabled.

An Earth Engine Account registered for non-commercial/research use.

Installation & Setup
Clone the repository:

Bash

git clone https://github.com/your-username/automotive-cover-decision.git
cd automotive-cover-decision
Dataset Acquisition:

Download the Car Depreciation Dataset from Kaggle.

Upload the dataset to your project environment.

Authentication: The notebook uses ee.Authenticate() to connect to your GEE account. Follow the on-screen prompts to grant access.

📊 Project Structure
1. Geospatial Analysis
The model focuses on a specific bounding box for Kigali to extract:

Temperature: Converted from Kelvin to Celsius.

Precipitation: Converted from meters to millimeters. The data is sampled at an ~11km scale and converted into a Pandas DataFrame for analysis.

2. Machine Learning Pipeline
Target Variable: Expected_Loss_USD.

Features: Includes integrated climate data (Temp/Precip) and vehicle features.

Sample Output: The notebook successfully predicts expected losses (e.g., $14,046.41).

🌐 Deployment
You can deploy this model using:

1. Flask: Follow the standard ML deployment patterns for REST APIs.
2. Streamlit: Recommended for building interactive dashboards to visualize risk based on location and weather.
3. Climate data sourced from the ECMWF ERA5-Land reanalysis via Google Earth Engine.
