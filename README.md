# 🔐 Cyber Security Threat Detection Project

## 📌 Project Overview
This project focuses on **detecting cyber security threats** using network traffic data.  
It analyzes logs to identify **malicious activity, attacker IPs, and suspicious patterns** using SQL and Python.

---

## 📁 Project Structure

```bash
Cyber-Security-Threat-Detection/
│
├── data/
│   └── cybersecurity_threat_detection.csv
│
├── sql/
│   ├── setup.sql
│   ├── basic_analysis.sql
│   └── attack_analysis.sql
│
├── python/
│   └── threat_analysis.ipynb
│
├── outputs/
│   ├── charts/
│   └── screenshots/
│
├── README.md
└── requirements.txt
```

---

## 🛠️ Technologies Used
- Python 🐍  
- SQL 🗄️  
- Pandas  
- NumPy  
- Matplotlib / Seaborn 📊  
- Jupyter Notebook  

---

## 📂 Project Workflow

### 🔹 1. Data Setup
- Created database and tables using `setup.sql`
- Loaded cybersecurity dataset into SQL

### 🔹 2. Basic Analysis (SQL)
- Analyzed network protocols (TCP, UDP, HTTP, HTTPS)
- Performed traffic filtering and grouping
- Identified general activity patterns

### 🔹 3. Attack Analysis (SQL)
- Identified top attacker IP addresses
- Detected brute-force attempts
- Analyzed user-agent behavior
- Filtered suspicious logs

### 🔹 4. Python Analysis
- Loaded dataset using Pandas
- Performed data cleaning
- Visualized attack patterns using graphs
- Identified malicious activity trends

---

## 🔍 Key Insights
- Most frequent attacker IPs were identified  
- Protocol-wise traffic distribution was analyzed  
- Suspicious login attempts were detected  
- High-risk network behavior patterns were found  

---

## 📊 Outputs Generated
- Attack distribution charts 📊  
- Top attacker IP visualizations  
- Protocol analysis graphs  
- Screenshots of results in `/outputs/`  

---

## 🚀 How to Run This Project

### Step 1: Setup Database
Run:
```bash
setup.sql
```

### Step 2: Load Dataset
Import `cybersecurity_threat_detection.csv` into SQL

### Step 3: Run SQL Analysis
Execute:
- `basic_analysis.sql`
- `attack_analysis.sql`

### Step 4: Run Python Notebook
Open:
```bash
threat_analysis.ipynb
```

Run all cells to see analysis and graphs

---

## 🎯 Project Outcome
- Built a complete cyber security threat analysis pipeline  
- Identified malicious network behavior patterns  
- Combined SQL + Python for real-world data analysis  
- Strengthened data analytics and security skills  

---

## 👩‍💻 Author
**Suchitra Mary**  
Aspiring Data Analyst | Cyber Security Enthusiast  
