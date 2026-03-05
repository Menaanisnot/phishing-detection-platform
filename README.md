# 🔐 Cyber Safety Awareness & Phishing Detection Platform

A cybersecurity project that detects phishing emails and malicious links using machine learning, URL analysis, and threat intelligence.

---

## 📌 Problem Statement

Phishing attacks are one of the most common cyber threats. Attackers send deceptive emails that appear legitimate in order to steal sensitive information such as passwords, financial data, and personal credentials.

Many users cannot easily distinguish phishing emails from legitimate ones. This project helps detect suspicious emails and malicious links before users interact with them.

---

## 💡 Solution

The **Cyber Safety Awareness & Phishing Detection Platform** analyzes email content and URLs to detect phishing attempts using multiple security layers.

The system uses:

- Machine learning for email classification
- Keyword-based phishing detection
- URL security analysis
- Threat intelligence from VirusTotal

---

## 🚀 Features

- AI based phishing email detection
- Social engineering keyword detection
- Domain impersonation detection
- IP address URL detection
- URL shortener detection
- VirusTotal threat intelligence integration
- Cybersecurity themed scanning interface

---

## 🏗 System Architecture
phishing-detector
│
├── app.py
├── detector.py
├── ml_model.py
├── virustotal_scan.py
├── CEAS_08.csv
│
├── templates
│ └── index.html
│
├── static
│ └── style.css
│
└── README.md


---

## ⚙ Installation

Clone the repository:


git clone https://github.com/yourusername/phishing-detection-platform.git


Move into the project directory:


cd phishing-detection-platform


Install dependencies:


pip install -r requirements.txt


Run the application:


python app.py


Open browser:


http://127.0.0.1:5000


---

## 🧪 Example Output


Risk Score: 80
Status: PHISHING

Risk Score: 5
Status: SAFE


---

## 🔮 Future Improvements

- Gmail inbox phishing scanning
- SPF / DKIM / DMARC authentication analysis
- Automatic URL extraction from emails
- Real-time phishing detection dashboard
- Threat visualization graphs

---

## 👨‍💻 Author

Renganathan  
Cybersecurity Student | Ethical Hacking Enthusiast
