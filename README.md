# ❤️ Heart Disease Prediction Application

A web-based machine learning application that predicts the risk of heart disease using K-Nearest Neighbors (KNN) algorithm. Built with Streamlit, this user-friendly interface allows individuals to assess their heart disease risk based on various health parameters.

## 🌐 Live Demo

You can access the deployed application at: [https://heartdiseasecheck-iiti.streamlit.app/](https://heartdiseasecheck-iiti.streamlit.app/)

## 📋 Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Input Parameters](#input-parameters)
- [How It Works](#how-it-works)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## ✨ Features

- **Interactive Web Interface**: Easy-to-use Streamlit web application
- **Real-time Prediction**: Instant heart disease risk assessment
- **Comprehensive Input Collection**: Captures all relevant health metrics
- **User-Friendly Design**: Intuitive sliders, dropdowns, and input fields
- **Visual Feedback**: Clear indicators for high/low risk predictions

## 🛠️ Technologies Used

- **Python 3.x**
- **Streamlit**: Web application framework
- **Scikit-learn**: Machine learning library (KNN model)
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Joblib**: Model serialization and loading

## 📦 Installation

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Step-by-Step Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/HeartDisease.git
   cd HeartDisease
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install required dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## 🚀 Usage

### Option 1: Use the Live Demo (Recommended)

Simply visit the deployed application at [https://heartdiseasecheck-iiti.streamlit.app/](https://heartdiseasecheck-iiti.streamlit.app/) - no installation required!

### Option 2: Run Locally

1. **Start the Streamlit application**
   ```bash
   streamlit run app.py
   ```

2. **Access the application**
   - The application will automatically open in your default web browser
   - Alternatively, navigate to `http://localhost:8501` in your browser

3. **Use the application**
   - Fill in your health parameters using the interactive controls
   - Click the **"Predict"** button to get your heart disease risk assessment
   - Review the prediction result (High Risk ⚠️ or Low Risk ✅)

## 📁 Project Structure

```
HeartDisease/
│
├── app.py                 # Main Streamlit application
├── KNN_heart.pkl         # Pre-trained KNN model
├── scaler.pkl            # Feature scaler for data preprocessing
├── columns.pkl           # Expected column names for the model
├── requirements.txt      # Python dependencies
└── README.md            # Project documentation
```

## 🔬 Input Parameters

The application collects the following health parameters:

| Parameter | Description | Range/Options |
|-----------|-------------|---------------|
| Age | Patient's age | 18-100 years |
| Sex | Biological sex | M (Male), F (Female) |
| Chest Pain Type | Type of chest pain | ATA, NAP, TA, ASY |
| Resting BP | Resting blood pressure | 80-200 mm Hg |
| Cholesterol | Serum cholesterol level | 100-600 mg/dL |
| Fasting BS | Fasting blood sugar > 120 mg/dL | 0 (No), 1 (Yes) |
| Resting ECG | Resting electrocardiogram results | Normal, ST, LVH |
| Max HR | Maximum heart rate achieved | 60-220 bpm |
| Exercise Angina | Exercise-induced angina | Y (Yes), N (No) |
| Oldpeak | ST depression induced by exercise | 0.0-6.0 |
| ST Slope | Slope of peak exercise ST segment | Up, Flat, Down |

## 🧠 How It Works

1. **Data Collection**: The application collects user input through an interactive web interface
2. **Data Preprocessing**: Input data is transformed into the format expected by the model:
   - Categorical variables are one-hot encoded
   - Missing features are filled with zeros
   - Features are scaled using the pre-trained scaler
3. **Prediction**: The pre-trained KNN model processes the scaled input
4. **Result Display**: The prediction result (High Risk or Low Risk) is displayed to the user

## ⚠️ Important Disclaimer

**This application is for educational and informational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. Always seek the advice of your physician or other qualified health provider with any questions you may have regarding a medical condition. Never disregard professional medical advice or delay in seeking it because of something you have seen in this application.**

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute to this project, please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE) (or specify your preferred license).

## 👤 Author

**Abhishek**

- GitHub: [@abhishek130904](https://github.com/abhishek130904)
- Email: rajabhishek4444@gmail.com

---

⭐ If you find this project helpful, please consider giving it a star on GitHub!

