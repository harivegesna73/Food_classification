# Food_classification
:# 🍽️ NutriScan - Food Classification & AI-Powered Diet Planner

> An intelligent deep learning system that classifies food images and generates personalized recipes & diet plans using **Google Gemini AI**.

---

## 🎯 Project Overview

**NutriScan** is an AI-powered application that combines **deep learning-based food classification** with **AI-generated recipes and diet recommendations**.  
It identifies food items from images and provides **nutritional analysis** and **personalized diet planning** suggestions using Google’s Gemini API.

---

## 🔍 Key Features

- 🍛 **11 Food Category Classification** using a fine-tuned CNN model  
- 💻 **Streamlit Web Interface** for real-time interaction  
- 🤖 **Gemini AI Integration** for:
  - Recipe generation  
  - Nutritional analysis  
  - Personalized meal & diet planning  
- ⚙️ **Model Fine-Tuning** and optimization techniques implemented in `apr10.ipynb`  

---


## 🚀 Installation & Setup

### 🧩 Prerequisites
Make sure you have **Python 3.10+** installed.

### ⚙️ Installation
```bash
# Clone the repository
git clone https://github.com/username/NutriScan.git
cd NutriScan

# Install dependencies
pip install -r requirements.txt
▶️ Run the Application
streamlit run app.py
🧠 Model Details
🔹 Model Architecture
Base Model: MobileNetV2 / ResNet50 (Transfer Learning)
Optimizer: Adam
Loss Function: Categorical Cross-Entropy
Regularization: Dropout & Batch Normalization
🔹 Training Configuration
Epochs: 50 (with Early Stopping)
Learning Rate Scheduling: ReduceLROnPlateau
Data Augmentation: Rotation, Zoom, Flip, and Brightness variations
Performance Metrics: Accuracy, Precision, Recall, F1-Score
📊 Results
Metric	Score
Training Accuracy	96%
Validation Accuracy	~94%
F1 Score	0.93
🤖 AI Integration (Gemini API)
🔹 Recipe Generation
After classifying the food item, the app queries Google Gemini AI to generate:
Related recipes
Nutritional values
Cooking instructions
🔹 Personalized Diet Planning
Gemini AI tailors diet plans based on:
Detected food type
User dietary goals (e.g., weight loss, diabetic-friendly, protein-rich)
Ingredient preferences
Example Prompt Used:
“Generate a 3-day vegetarian meal plan based on the detected food: Paneer Butter Masala.”
📈 Training Process Overview
Step	Description
1. Data Preprocessing	Image resizing, normalization, and augmentation
2. Model Training	CNN fine-tuning with transfer learning
3. Optimization	Learning rate scheduling and early stopping
4. Evaluation	Confusion matrix and performance metrics visualization
🧩 Technical Stack
Component	Technology
Frontend	Streamlit
Backend	TensorFlow / Keras
AI Integration	Google Gemini API
Language	Python
Visualization	Matplotlib, Seaborn
Deployment	Streamlit Cloud / Localhost
💡 Future Enhancements
🍱 Multi-food image detection (plate-level analysis)
🧮 Calorie estimation using portion size detection
📱 Integration with wearables for real-time diet monitoring
🗂️ Expansion to 50+ food categories
