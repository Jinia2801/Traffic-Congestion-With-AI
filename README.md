# AI Traffic Congestion & Visual Intelligence Platform

A full-stack, applied-AI proof of concept designed to monitor, detect, and forecast traffic congestion using Deep Learning, Computer Vision, and real-time social media data. 

## 🚀 Features

This project tackles traffic intelligence from three different angles, brought together in a single React dashboard:

1. **Computer Vision (CNN) Traffic Detection:** 
   Upload an image or video frame of a road, and the Convolutional Neural Network (CNN) instantly processes the visual feed to determine if the area is "Congested" or "Uncongested".
2. **Time-Series Forecasting (LSTM):** 
   Select a specific junction and future time. The Long Short-Term Memory (LSTM) model evaluates historical traffic patterns (time of day, day of week, historical vehicle density) to output a probability percentage of severe traffic.
3. **Live Twitter Event Detection:** 
   A real-time pipeline that scrapes live tweets regarding traffic. A rule-based NLP script categorizes the tweets to detect unpredictable edge cases like accidents, road repairs, and protests.

## 🛠️ Tech Stack

* **Frontend:** React.js, HTML, CSS
* **Backend & Inference Serving:** Python, Flask, REST APIs
* **Machine Learning:** TensorFlow / Keras (CNN & LSTM), Pandas, Scikit-learn, NumPy
* **Data Pipelines:** Tweepy (Twitter API)

## 📂 Project Structure

* `/src`: The React frontend application containing the UI dashboard.
* `/backend`: Contains the Python backend inference servers.
  * `app.py`: Flask API serving the CNN Computer Vision model (Port 5001). Also serves the live Tweets JSON.
  * `lstm_app.py`: Flask API serving the LSTM Forecasting model (Port 5003).
  * `tweets_realtime.py`: Script to continuously scrape and analyze traffic tweets.
  * `/models`: Directory storing the trained `.h5` and `.keras` models.

## ⚙️ How to Run Locally

### 1. Start the Backend APIs
Open two separate terminal windows. Navigate to the `/backend` folder in both.

**Run the CNN Model Server (Port 5001):**
```bash
cd backend
python app.py
```

**Run the LSTM Forecasting Server (Port 5003):**
```bash
cd backend
python lstm_app.py
```

### 2. Start the Frontend Dashboard
Open a third terminal window at the root of the project to start the React app.

```bash
npm install
npm start
```
The dashboard will automatically open in your browser at `http://localhost:3000`.

*(Note: Due to GitHub file size limits, the original heavy `.h5` model files and training CSV datasets are excluded via `.gitignore`. If running from a fresh clone, you will need to generate or provide the models in the `backend/models` directory for the servers to boot.)*
