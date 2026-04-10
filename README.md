# 🎙️ AI Voice-Controlled Smart Assistant (NLP + ML)


## 🟣 📌 Overview
This project is an **AI-powered voice-controlled system** that uses **Natural Language Processing (NLP)** and **Machine Learning** to understand user voice commands and perform actions.

The system listens to spoken input, converts it into text, and intelligently predicts whether to turn an LED **ON or OFF** based on the command.

---

## 🟢 🚀 Features
✔️ Voice command recognition using microphone  
✔️ Speech-to-text conversion  
✔️ NLP-based text processing  
✔️ Machine Learning prediction (ON/OFF classification)  
✔️ Real-time response system  
✔️ Continuous listening loop  

---

## 🔵 🛠️ Tech Stack
**Language:** Python  

**Libraries:**  
- SpeechRecognition  
- Scikit-learn  
  - CountVectorizer  
  - LogisticRegression  

**API:**  
- Google Speech Recognition API  

---

## 🟡 📂 Project Structure
```
├── new.py              # Main application file
├── README.md           # Project documentation
```

---

## 🟠 ⚙️ Installation & Setup

### 🔹 Clone the Repository
```
git clone https://github.com/your-username/voice-ml-assistant.git
cd voice-ml-assistant
```

### 🔹 Create Virtual Environment
```
python -m venv venv
venv\Scripts\activate
```

### 🔹 Install Dependencies
```
pip install speechrecognition scikit-learn pyaudio
```

> ⚠️ If `pyaudio` fails, install using a precompiled wheel.

---

## 🔴 ▶️ How to Run
```
python new.py
```

🎤 Speak commands like:
- "Turn on the light"
- "Switch off"
- "Power on"

💡 The system will predict:
```
RESULT: LED ON
```

---

## 🧠 🟤 How It Works
1. 🎤 Capture voice input  
2. 🧠 Convert speech into text  
3. 🔤 Convert text into numerical features using **CountVectorizer**  
4. 🤖 Use **Logistic Regression model** to classify command  
5. 💡 Output action → LED ON / OFF  

---

## 🔷 🎯 Machine Learning Approach
- **Model:** Logistic Regression  
- **Feature Extraction:** Bag of Words (CountVectorizer)  
- **Task:** Binary Classification (ON = 1, OFF = 0)  

---

## 🟩 📸 Example Output
```
Say something...
Listening...
You said: turn on the light
RESULT: LED ON
```

---

