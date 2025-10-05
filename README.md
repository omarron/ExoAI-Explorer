# ExoAI Explorer  
**Discover exoplanets using AI and NASA’s Kepler data**

ExoAI Explorer is an interactive **Streamlit web app** that uses **machine learning** and **NASA’s open exoplanet datasets** to detect possible exoplanets.  
Users can enter a **Kepler ID** or upload a **light curve file** to predict whether a star’s brightness pattern indicates a planet passing in front of it.  

---

## Features  
- **AI-powered detection** — Uses a trained TensorFlow CNN model to identify exoplanets from light curves.  
- **Live Kepler data access** — Fetches and processes NASA Kepler mission data using `lightkurve`.  
- **Interactive interface** — Built with Streamlit for easy exploration and visualization.  
- **Upload support** — Test custom light curve CSV files.  
- **Data visualization** — Displays brightness variations and predicted planet probability.  

---

## Tech Stack  
- **Python 3.10+**  
- **TensorFlow / Keras** — Machine learning and model prediction  
- **Lightkurve** — Access to Kepler and TESS mission data  
- **Streamlit** — Front-end web app interface  
- **NumPy**, **Pandas**, **Matplotlib** — Data preprocessing and visualization  

---

## How It Works  
1. Users provide either a **Kepler ID** (e.g., `KIC 11442793`) or upload a **CSV** file containing light curve data.  
2. The app downloads or reads the data and normalizes the light curve.  
3. The trained CNN model (`models/exoai_cnn.h5`) analyzes the curve and predicts the probability of an exoplanet.  
4. The result and the star’s brightness curve are displayed instantly in the dashboard.  

---
