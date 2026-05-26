# Patient Readmission Risk Prediction System

## 📊 Overview
The **Patient Readmission Risk Prediction System** is a full-stack, AI-powered healthcare platform designed to identify patients at high risk of hospital readmission within a 30-day window. Built using the MIMIC-III clinical database format, it leverages big component data processing and machine learning to assist healthcare providers in making data-driven clinical decisions.

The system combines a **React** frontend for clinical workflow, a **Spring Boot** backend for secure business logic, and **Apache Spark** for high-performance machine learning and data engineering.

---

## 🚀 Key Features
- **Predictive Analytics**: Real-time readmission risk scoring using Gradient-Boosted Trees (GBT).
- **Spark ETL Pipeline**: Automated extraction, transformation, and loading of clinical data (patients, admissions, lab results).
- **Clinical Dashboard**: Overview of patient statistics and high-risk alerts.
- **Prediction History**: Tracking and auditing of past predictions for clinical reviews.
- **Secure Authentication**: Role-based access control (Admin, Doctor, Patient) using JWT.
- **Distributed Storage**: HDFS integration for scalable clinical dataset and model storage.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: React 18+
- **Build Tool**: Vite
- **Routing**: React Router 6
- **Styling**: Vanilla CSS with modern aesthetics
- **Icons**: Lucide React

### Backend
- **Framework**: Spring Boot 2.7.18
- **Language**: Java 11
- **Security**: Spring Security + JWT + BCrypt
- **ORM**: Spring Data JPA / Hibernate

### Data Science & ML
- **Engine**: Apache Spark 3.5.1
- **ML Library**: Spark MLLib (GBTClassifier)
- **Data Format**: Parquet & CSV (MIMIC-III structure)
- **Storage**: Hadoop HDFS 3.4.1

### Database
- **Metadata**: PostgreSQL (User accounts, logs, prediction history)
- **Clinical Data**: Hadoop HDFS

---

## 📂 Project Structure

```text
Patient-Readmission-Risk-Prediction/
├── frontend/                     # React Application
│   ├── src/
│   │   ├── components/           # UI Components (Auth, Patients, Predictions)
│   │   ├── services/             # API and Auth services
│   │   └── App.jsx               # Main routing and layout
│   └── vite.config.js            # Vite configuration
├── patient-readmission-prediction/ # Spring Boot Backend
│   ├── src/main/java/com/healthcare/readmission/
│   │   ├── api/                  # API Exception handling
│   │   ├── auth/                 # Security & Session management
│   │   ├── config/               # App & Spark configuration
│   │   ├── controller/           # REST Endpoints
│   │   ├── etl/                  # Spark-based Data Processing (DataLoader, FeatureEngineer)
│   │   ├── model/                # ML Modeling (ReadmissionModel.java)
│   │   └── service/              # Logic Layer (PredictionService)
│   ├── src/main/resources/       # App properties & SQL scripts
│   └── pom.xml                   # Maven dependencies
├── data/                         # Local data placeholders
│   ├── raw/                      # Raw clinical datasets
│   ├── processed/                # Engineered features (Parquet)
│   └── models/                   # Serialized Spark ML models
└── README.md                     # Project documentation
```

---

## 🏗️ Architecture
The system follows a modern multi-tier architecture:
1.  **Client Tier**: React SPA handles user interaction and displays risk assessments.
2.  **API Tier**: Spring Boot manages authentication, database transactions, and coordinates Spark tasks.
3.  **ML Tier**: Apache Spark (embedded) executes complex feature aggregation and model inference.
4.  **Storage Tier**: PostgreSQL stores structured metadata; HDFS stores heavy clinical data and serialized models.

---

## ⚙️ Installation & Setup

### Prerequisites
- **Java 11 JDK** (Required for Spark 3.5)
- **Node.js** (v16+)
- **PostgreSQL** (Running on port 5432)
- **Hadoop/HDFS** (Running on port 9000 - optional for local dev if paths are adjusted)

### Database Setup
1. Create a database named `readmissiondb` in PostgreSQL.
2. The schema will be automatically created by Hibernate on first run.

### Backend Setup
```bash
cd patient-readmission-prediction
mvn clean install
mvn spring-boot:run
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

---

## 🧪 Machine Learning Workflow
The `ReadmissionModel.java` defines the training pipeline:
1.  **Data Loading**: Clinical data is loaded from HDFS/Local sources.
2.  **Feature Engineering**: 18 lab test aggregations (Min, Max, Mean) + demographic features (Age, Gender, Insurance).
3.  **Categorical Encoding**: String indexing for non-numeric features.
4.  **Model**: GBTClassifier (Gradient-Boosted Trees) with stratified splitting for class balance.
5.  **Metrics**: Evaluation using Area Under ROC, Area Under PR, and F1-Score.

---

## 🔑 Default Credentials
If clinical data is pre-loaded:
- **Admin**: `admin@healthcare.com` / `admin123` (Example)
- **Doctor**: `doctor@healthcare.com` / `doctor123` (Example)

---

## 📝 Important Design Decisions
- **Embedded Spark**: Running Spark within the Spring Boot application simplifies deployment for small-to-medium datasets while allowing scaling to a cluster later.
- **HDFS Integration**: Chosen to handle large-scale MIMIC-III datasets which can exceed local disk capabilities in production.
- **Stratified Splitting**: Critical for readmission prediction due to typical class imbalance (fewer readmissions than discharges).

---

## 🚀 Future Improvements
- Implement **Model explainability** (SHAP/LIME) to show doctors *why* a patient is high risk.
- Add support for **Deep Learning** models using Deeplearning4j.
- Real-time **HL7 FHIR** integration for live clinical data streams.
