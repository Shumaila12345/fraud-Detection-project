# 🚀 E-Commerce Fraud Detection System (Multi-Agent + AI)

## 📌 Overview

This project is an intelligent **E-Commerce Fraud Detection System** that combines **Machine Learning (ANN)**, **rule-based behavioral analysis**, and **AI-powered reporting** to detect fraudulent transactions.

The system uses a **multi-agent architecture** where different agents collaborate to analyze transactions and generate final decisions.

---

## 🧠 Key Features

* 🔹 Fraud detection using Artificial Neural Network (ANN)
* 🔹 Rule-based Behavioral Risk Analysis
* 🔹 Multi-agent system for decision making
* 🔹 AI-generated fraud analysis reports
* 🔹 Real-time transaction evaluation
* 🔹 Fallback logic when AI model is unavailable

---

## 🏗️ System Architecture

The system consists of the following agents:

### 1. Behavioral Risk Agent

* Applies rule-based checks (amount, CVV, AVS, distance, etc.)
* Flags suspicious transactions

### 2. ANN Agent

* Uses machine learning model to predict fraud probability
* Includes fallback heuristic if model is unavailable

### 3. Coordinator Agent

* Combines results from ANN and Behavioral Agent
* Makes final decision: **SAFE / FRAUD / REVIEW**

### 4. LLM Reporter

* Generates human-readable fraud analysis reports
* Uses OpenAI API (optional)
* Includes fallback text generation

---

## 🛠️ Technologies Used

* **Python**
* **Machine Learning (ANN - TensorFlow/Keras)**
* **OpenAI API (optional)**
* **Multithreading & Queues**
* **Git & GitHub**

---

## 📂 Project Structure

```id="3rq3df"
├── agentSystem.py        # Main multi-agent system
├── llm_agent.py          # LLM decision/reporting agent
├── model/                # Trained ANN model (if included)
├── data/                 # Dataset (optional)
├── README.md             # Project documentation
```

---

## ⚙️ How It Works

1. User provides transaction data
2. Behavioral Agent analyzes rules
3. ANN Agent predicts fraud probability
4. Coordinator Agent combines both results
5. LLM Reporter generates final explanation

---

## ▶️ How to Run

### Step 1: Install dependencies

```id="7dh2dl"
pip install -r requirements.txt
```

### Step 2: Set API Key (Optional for AI Reports)

```id="y1d4cj"
set OPENAI_API_KEY=your_api_key_here
```

### Step 3: Run the system

```id="w5c13s"
python agentSystem.py
```

---

## 🧪 Sample Input

```id="pm27tf"
{
  "amount": 1200,
  "avg_amount_user": 100,
  "shipping_distance_km": 800,
  "avs_match": "no",
  "cvv_result": "yes",
  "three_ds_flag": "no"
}
```

---

## 📊 Output

* Fraud Probability (ANN)
* Behavioral Analysis
* Final Decision (SAFE / FRAUD / REVIEW)
* AI-generated Report

---

## 🔐 Security Note

* API keys are NOT included in this repository
* Use environment variables to configure sensitive data

---

## 🚀 Future Improvements

* Web-based dashboard (React / Flask)
* Real-time API integration
* Advanced ML models
* Deployment on cloud

---

## 👩‍💻 Author

**Shumaila Munsib**
Software Engineering Student

---



This project was developed as part of learning and exploring **AI, Machine Learning, and Multi-Agent Systems**.
