3








# Vigilante Health - Architecture Diagrams

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INTERFACE LAYER                     │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │           Web Browser (index.html)                 │    │
│  │  - Health Data Input Form                          │    │
│  │  - Results Display                                │    │
│  │  - JavaScript API Client                          │    │
│  └───────────────────┬──────────────────────────────┘    │
│                      │ HTTP (GET/POST)                     │
└──────────────────────┼──────────────────────────────────────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                        │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │              Flask Web Server (app.py)              │    │
│  │                                                      │    │
│  │  Routes:                                            │    │
│  │  ├─ GET  /          → Serve HTML                    │    │
│  │  └─ POST /predict   → Risk Prediction              │    │
│  │                                                      │    │
│  │  Functions:                                         │    │
│  │  ├─ load_model()    → Load RF model                │    │
│  │  ├─ index()         → Render frontend               │    │
│  │  └─ predict()      → Process & predict             │    │
│  └───────────────────┬──────────────────────────────┘    │
│                      │                                       │
└──────────────────────┼──────────────────────────────────────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│                    MACHINE LEARNING LAYER                    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │         Random Forest Model (rf_model.pkl)         │    │
│  │                                                      │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐        │    │
│  │  │ Tree 1   │  │ Tree 2   │  │ Tree 100  │        │    │
│  │  │          │  │          │  │          │        │    │
│  │  │ Decision │  │ Decision │  │ Decision │        │    │
│  │  │ Rules    │  │ Rules    │  │ Rules    │        │    │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘        │    │
│  │       │             │              │                │    │
│  │       └─────────────┼──────────────┘                │    │
│  │                     │                                │    │
│  │              ┌──────▼──────┐                        │    │
│  │              │   Voting    │                        │    │
│  │              │  Mechanism   │                        │    │
│  │              └──────┬──────┘                        │    │
│  │                     │                                │    │
│  │              ┌──────▼──────┐                        │    │
│  │              │  Prediction │                        │    │
│  │              │  + Confidence│                        │    │
│  │              └─────────────┘                        │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## 🔄 Data Flow Diagram

### Training Phase (Offline)

```
┌─────────────────┐
│ train_model.py  │
└────────┬────────┘
         │
         ├─→ Generate Synthetic Data (800 records)
         │   └─→ synthetic_vigilante_data.csv
         │
         ├─→ Split Data (80/20)
         │   ├─→ Training Set (640 records)
         │   └─→ Test Set (160 records)
         │
         ├─→ Train Random Forest
         │   ├─→ 100 Decision Trees
         │   ├─→ Learn Patterns
         │   └─→ Evaluate Performance
         │
         └─→ Save Model
             ├─→ rf_model.pkl (model + features)
             └─→ sample_test_data.csv
```

### Prediction Phase (Online)

```
User Input (Web Form)
         │
         ↓
┌─────────────────┐
│  Health Data    │
│  - HR_mean: 70  │
│  - BP_sys: 120  │
│  - SpO2: 97     │
│  - ... (10 total)│
└────────┬────────┘
         │
         ↓ HTTP POST
┌─────────────────┐
│  Flask API      │
│  /predict       │
└────────┬────────┘
         │
         ├─→ Validate Input
         ├─→ Extract Features
         │
         ↓
┌─────────────────┐
│ Load Model      │
│ rf_model.pkl    │
└────────┬────────┘
         │
         ↓
┌─────────────────┐
│ Random Forest   │
│ 100 Trees Vote  │
└────────┬────────┘
         │
         ├─→ Tree 1: "Low Risk"
         ├─→ Tree 2: "Medium Risk"
         ├─→ Tree 3: "High Risk"
         ├─→ ... (97 more trees)
         │
         ↓ Majority Vote
┌─────────────────┐
│ Final Result    │
│ - Risk: High    │
│ - Confidence: 87%│
└────────┬────────┘
         │
         ↓ JSON Response
┌─────────────────┐
│ Frontend Display│
│ - Risk Card     │
│ - Explanation   │
│ - Recommendations│
└─────────────────┘
```

## 🌳 Random Forest Decision Process

```
Input: [HR=85, BP=145, SpO2=92, Temp=37.1, Sleep=5, Activity=0.2, Prakriti=P]

                    ┌─────────────────┐
                    │  Input Features │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ↓                    ↓                    ↓
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   Tree 1      │   │   Tree 2      │   │   Tree 100    │
│               │   │               │   │               │
│ BP > 140?     │   │ HR > 80?      │   │ SpO2 < 95?    │
│   Yes         │   │   Yes         │   │   Yes         │
│   ↓           │   │   ↓           │   │   ↓           │
│ SpO2 < 95?    │   │ Sleep < 6?   │   │ BP > 140?     │
│   Yes         │   │   Yes         │   │   Yes         │
│   ↓           │   │   ↓           │   │   ↓           │
│ HIGH RISK     │   │ HIGH RISK     │   │ HIGH RISK     │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Voting Box     │
                    │                 │
                    │ High: 75 votes  │
                    │ Med:  20 votes  │
                    │ Low:   5 votes  │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Final Prediction│
                    │                 │
                    │ HIGH RISK       │
                    │ Confidence: 75% │
                    └─────────────────┘
```

## 📦 Component Dependencies

```
┌─────────────────────────────────────────┐
│           Application Layer             │
│                                         │
│  ┌──────────┐      ┌──────────┐        │
│  │ app.py   │─────→│index.html│        │
│  └────┬─────┘      └──────────┘        │
│       │                                  │
│       │ depends on                       │
│       ↓                                  │
│  ┌──────────┐                           │
│  │rf_model  │                           │
│  │.pkl      │                           │
│  └────┬─────┘                           │
└───────┼─────────────────────────────────┘
        │
        │ created by
        ↓
┌─────────────────────────────────────────┐
│         Training Layer                  │
│                                         │
│  ┌──────────────┐                       │
│  │train_model.py│                       │
│  └──────┬───────┘                       │
│         │                                │
│         │ uses                           │
│         ↓                                │
│  ┌──────────────┐                       │
│  │preprocess.py │                       │
│  └──────────────┘                       │
│                                         │
│  ┌──────────────────────┐               │
│  │synthetic_vigilante   │               │
│  │_data.csv             │               │
│  └──────────────────────┘               │
└─────────────────────────────────────────┘
```

## 🔌 API Request/Response Flow

```
┌─────────────┐
│   Client    │
│  (Browser)   │
└──────┬───────┘
       │
       │ 1. GET /
       ↓
┌─────────────┐
│   Flask     │
│   Server    │
└──────┬───────┘
       │
       │ 2. Render index.html
       ↓
┌─────────────┐
│   Browser   │
│  Displays   │
│    Form     │
└──────┬───────┘
       │
       │ 3. User fills form
       │ 4. POST /predict
       │    {JSON data}
       ↓
┌─────────────┐
│   Flask     │
│   Server    │
└──────┬───────┘
       │
       │ 5. Validate & Process
       │ 6. Load Model
       │ 7. Predict
       ↓
┌─────────────┐
│   Random    │
│   Forest    │
└──────┬───────┘
       │
       │ 8. Return prediction
       ↓
┌─────────────┐
│   Flask     │
│   Server    │
└──────┬───────┘
       │
       │ 9. JSON Response
       │    {prediction, confidence}
       ↓
┌─────────────┐
│   Browser   │
│  Displays   │
│   Results   │
└─────────────┘
```

## 🎯 Feature Importance (Conceptual)

```
Random Forest can identify which features matter most:

┌─────────────────────┬──────────┐
│ Feature             │ Importance│
├─────────────────────┼──────────┤
│ Blood Pressure      │ ████████ │ High
│ Oxygen Saturation   │ ███████  │ High
│ Heart Rate          │ ██████   │ Medium
│ Sleep Hours         │ ████     │ Medium
│ Temperature         │ ███      │ Low
│ Activity Level      │ ██       │ Low
│ Prakriti Type       │ ██       │ Low
│ Heart Rate Variability│ █      │ Low
└─────────────────────┴──────────┘

Note: Actual importance would be calculated using
model.feature_importances_ after training.
```

## 🔄 State Management

```
┌─────────────────────────────────────┐
│         Application State           │
│                                     │
│  Model: Loaded once at startup      │
│  ├─ rf_model.pkl                   │
│  ├─ Feature order                  │
│  └─ Ready for predictions          │
│                                     │
│  Requests: Stateless                │
│  ├─ No session storage             │
│  ├─ Each request independent        │
│  └─ No user data persistence        │
│                                     │
│  Files: Read-only during runtime    │
│  ├─ Model file (read)               │
│  └─ No writes during prediction     │
└─────────────────────────────────────┘
```

## 🚀 Deployment Architecture (Future)

```
┌─────────────────────────────────────────┐
│         Load Balancer                  │
└──────────────┬─────────────────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
    ↓          ↓          ↓
┌────────┐ ┌────────┐ ┌────────┐
│Flask   │ │Flask   │ │Flask   │
│Instance│ │Instance│ │Instance│
│  1     │ │  2     │ │  3     │
└───┬────┘ └───┬────┘ └───┬────┘
    │          │          │
    └──────────┼──────────┘
               │
               ↓
    ┌──────────────────┐
    │  Shared Storage   │
    │  (Model File)     │
    │  rf_model.pkl     │
    └──────────────────┘
```
