# 🌍 RakshaNet IoT Backend

### Hyper-Local Landslide & Flood Prediction System

RakshaNet is an **AI-powered IoT disaster prediction backend** designed to monitor environmental conditions and detect early warning signals for **landslides and floods** using **machine learning models and real-time sensor simulation**.

The system processes environmental data such as rainfall, soil moisture, river water levels, and atmospheric conditions to predict disaster risks in **hyper-local geographic regions**.

---

# 🚀 Tech Stack

<p align="center">

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>

<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>

<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>

<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>

<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>

<img src="https://img.shields.io/badge/Joblib-FF6F00?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>

<img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white"/>

</p>

---

# 🧠 Key Features

- 🌧 Environmental monitoring simulation  
- 🤖 Machine learning disaster prediction  
- 📡 IoT sensor simulation environment  
- ⚡ Real-time data streaming  
- 📊 Synthetic training data generation  
- 🚨 Disaster risk prediction engine  

---

# ⚙️ System Architecture

```
IoT Sensors / Simulator
        │
        ▼
Data Ingestion API
        │
        ▼
Data Processing Pipeline
        │
        ▼
Machine Learning Models
        │
        ▼
Risk Prediction Engine
        │
        ▼
Alert System
```

---

# 📁 Project Structure

```
rakshanet-iot-backend
│
├── backend
│   ├── main.py
│   ├── generate_data.py
│   ├── train_model.py
│   ├── train_time_model.py
│   ├── seed_db.py
│   └── test_server.py
│
├── simulator
│   ├── advanced_simulator.py
│   ├── fake_hardware.py
│   ├── live_realtime.py
│   └── live_simulation.py
│
├── models
│   ├── rakshanet_brain.pkl
│   └── rakshanet_time_oracle.pkl
│
├── data
│   └── rakshanet_training_data.csv
│
├── requirements.txt
└── README.md
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/rakshanet-iot-backend.git
cd rakshanet-iot-backend
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶ Running the Backend

```bash
python backend/main.py
```

---

# 🔁 Running the IoT Simulator

```bash
python simulator/live_simulation.py
```

The simulator will start sending **environmental sensor data** to the backend.

---

# 🧪 Training Machine Learning Models

Generate dataset

```bash
python backend/generate_data.py
```

Train prediction model

```bash
python backend/train_model.py
```

Train time prediction model

```bash
python backend/train_time_model.py
```

---

# 📊 Example Prediction Workflow

```
Rainfall Sensor Data
        │
        ▼
Backend API
        │
        ▼
Feature Processing
        │
        ▼
RakshaNet ML Model
        │
        ▼
Risk Prediction
        │
        ▼
Alert Generation
```

---

# 🌐 Future Improvements

- Real IoT sensor integration  
- Cloud deployment  
- Mobile alert system  
- GIS disaster mapping  
- Real-time dashboards  

---

# 👨‍💻 Author

**Gayan Kaushalya**

AI • IoT • Full-Stack Developer

---

# 📜 License

This project is licensed under the **MIT License**.

---

# ⭐ Support

If you like this project, give it a **star ⭐ on GitHub**.
