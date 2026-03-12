# 🎓 EduSense – Post Session Emotion Recognition

## 📖 Overview

**EduSense – Post Session Emotion Recognition** is an AI-powered educational analytics system designed to analyze student emotions and detect confusion after a learning session. The system processes student interaction logs and identifies emotional patterns that may indicate confusion or difficulty in understanding course material.

The project aims to assist educators by providing insights into student engagement and emotional responses during a session. By detecting confusion signals and analyzing behavioral data, the system helps instructors identify students who may require additional support or clarification.

---

## 📂 Project Structure

```
edusense-post-session-emotion-recognition
│
├── app
│   ├── detect_confusion.py            # Detects confusion patterns from emotion data
│   ├── face_tracker.py                # Tracks detected faces from session inputs
│   ├── generate_whatsapp_numbers.py   # Generates contact data for students
│   ├── log_generator.py               # Generates emotion log data
│
├── dashboard
│   └── index.html                     # Visualization dashboard for emotion analytics
│
├── data
│   └── logs                           # Emotion and confusion detection logs
│
├── serve_data.py                      # Backend server to provide data to dashboard
```

---

## 📊 Data Logs

The system stores student emotion and confusion analysis in the **data/logs** directory.

Example files include:

* `StudentName.json` → Raw emotion analysis logs
* `StudentName_detected_confusion.json` → Confusion detection results
* `whatsapp_numbers.json` → Student contact information

These files are generated during system execution and used for dashboard visualization.

---

## ⚙️ Tech Stack

### Programming Language

* Python

### Data Handling

* JSON-based logging system

### Emotion Processing

* Emotion log analysis
* Confusion detection algorithms

### Visualization

* HTML Dashboard
* JavaScript data visualization

---

## 🔍 How It Works

### 1. Emotion Log Generation

The system generates emotion-related logs for each student session using `log_generator.py`.

### 2. Face Tracking

The `face_tracker.py` module simulates tracking of student facial inputs during a session.

### 3. Confusion Detection

The `detect_confusion.py` script analyzes emotion data and identifies patterns that indicate confusion.

### 4. Data Serving

The `serve_data.py` script acts as a lightweight server to provide log data to the visualization dashboard.

### 5. Dashboard Visualization

The dashboard (`index.html`) displays student emotion insights and confusion detection results.

---

## 🛠 Setup & Installation

### 1. Clone the Repository

```
git clone https://github.com/Shruti-Kagale/edusense-post-session-emotion-recognition.git
cd edusense-post-session-emotion-recognition
```

---

### 2. Install Dependencies

```
pip install pandas numpy
```

---

### 3. Run the Data Server

```
python serve_data.py
```

---

### 4. Open the Dashboard

Open the following file in your browser:

```
dashboard/index.html
```

The dashboard will visualize student emotion analytics and confusion detection results.

---

## 📌 Output

The system generates logs such as:

```
Student: Aanya
Emotion Score: Confusion Detected
Timestamp: 2026-03-12T20:15:32
```

These logs are then visualized in the dashboard.

---

## 🚀 Applications

* Educational analytics
* Student engagement monitoring
* AI-driven learning support
* Emotion-aware learning environments

---

## 👩‍💻 Author

**Shruti Kagale**

This project demonstrates how AI-based emotion recognition and behavioral analytics can be used to improve student learning experiences and support data-driven educational insights.
