# DataExplorer-ML-Web-App

**DataExplorer ML** is a privacy-focused, **No-Code Machine Learning** web app that enables anyone to **explore, clean, engineer features, and train ML models** directly in the browser—without writing code.

🌐 **Here is the site:** 👉 **https://eyasu-data-explorer-web-app.vercel.app/**

- **100% Client-Side Processing** → your data **never leaves your device**  
- **No coding required** to build and train ML models  
- **Interactive dashboards & visualizations**  
- **Model evaluation and prediction support**  
- **Data + model export ready**

---

##  What the Project Does

### 📊 1. Data Exploration
- Upload datasets in **CSV, TSV, JSON, Excel**
- View structure, column types, statistics
- **Search, sort, filter, edit** data instantly in the UI

### 🧹 2. Data Cleaning
- Handle missing values (drop / mean / median / mode)
- Remove duplicates
- Detect and manage **outliers**
- Normalize numeric columns
- Detailed **column-wise analysis** to find quality issues

### 🔧 3. Feature Engineering & Encoding
- Encode categorical/text data using:
  - **One-Hot Encoding**
  - **Label Encoding**
  - **TF-IDF** for text processing

### 📈 4. Interactive Dashboard & Visualizations
- Includes KPI panels & charts:
  - Bar, Line, Pie, Scatter
  - Heatmaps, Boxplots, Pair Plots
  - Histograms, Faceted charts and more

### 🤖 5. No-Code Machine Learning
Train ML models without any code using popular algorithms:

| 🧠 Algorithm | Task |
|------------|------|
| Logistic Regression | Classification |
| Linear Regression | Regression |
| SVM | Classification  |
| Decision Tree | Both |
| Random Forest | Both |
| Neural Networks | Both |
| XGBoost | Both |

- Configure **hyperparameters** using UI controls
- Start model training with one click

### 🔍 6. Model Evaluation & Prediction
- Generates:
  - Accuracy, RMSE, R², confusion matrix
  - Feature importance insights
  - Error analysis panels
- Make:
  - **Single predictions**
  - **Batch predictions** from new datasets

### 📤 7. Export Support
- Download cleaned datasets
- Export trained models for external use

---

## 🧰 Tech Stack

All processing runs **client-side** using a modern, fast, and scalable stack:

### 🔥 Core Technologies
- **React** → dynamic component-based UI
- **TypeScript** → for type safety and maintainable code
- **Vite** → ultra-fast bundling & HMR for development

### 📦 Main Libraries Used

| Category | Tools |
|--------|-------|
| State Management | Zustand |
| Routing | React Router DOM |
| Styling | Tailwind CSS + PostCSS + Autoprefixer |
| Animations | Framer Motion |
| Icons | Lucide React |
| Data Parsing | PapaParse (CSV/TSV), read-excel-file (Excel) |
| Data Handling | Danfo.js |
| Machine Learning | ml-knn, ml-random-forest, ml-matrix |
| Charts | Chart.js + react-chartjs-2 |

---

## 🔐 More About Client-Side Processing

DataExplorer ML **processes everything inside your browser**:

### Why?
- **Privacy First**: Data is not uploaded to any server
- **Zero Network Latency**: Faster processing
- **Offline capable**: Works without internet once loaded
- **Secure use for sensitive enterprise or personal data**

### How it Works Internally

No backend is required for ML execution. All computations run on the user's hardware using optimized JavaScript ML libraries.

---

## 🧠 How No-Code ML Works

A high-level explanation of the **No-Code ML pipeline**:

1. **Auto-Detect Features**
   - Identify input columns (X) and target column (Y)

2. **Transform the Data**
   - Convert files into matrix format using in-browser data tools

3. **Algorithm Execution**
   - ML libraries train models directly in JS

4. **Hyperparameter UI**
   - Input parameters are passed from UI into ML model constructors

5. **Model Output**
   - Training results are stored in app state
   - Metrics generated using matrix math and ML eval modules

6. **Prediction Layer**
   - Trained model functions are called on:
     - single input row OR
     - batch matrix from uploaded prediction file

No ML frameworks like Python or cloud execution are needed.

---

## 📌 Key Principles

| Principle | Description |
|----------|-------------|
| User-Friendly | Step-by-step guided workflows |
| No Code | All ML actions performed via UI |
| Open-Source | Transparent and community-driven |
| Privacy | Browser-only data processing |
| Extensible | Built on modular components |

---



