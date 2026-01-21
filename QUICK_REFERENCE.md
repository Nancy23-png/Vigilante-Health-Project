# Vigilante Health - Quick Reference Guide

## 🚀 Quick Start

```bash
# 1. Setup
python -m venv venv
.\venv\Scripts\Activate.ps1  # Windows
pip install -r requirement.txt

# 2. Train Model (One-time)
python train_model.py

# 3. Run Server
python app.py

# 4. Open Browser
http://127.0.0.1:5000/
```

## 📁 File Quick Reference

| File | Purpose | When to Use |
|------|---------|-------------|
| `app.py` | Flask web server | Run to start the application |
| `train_model.py` | Train ML model | Run once to create `rf_model.pkl` |
| `preprocess.py` | Data utilities | Use when working with real data |
| `index.html` | Frontend UI | Automatically served by Flask |
| `rf_model.pkl` | Trained model | Loaded automatically by app.py |
| `requirement.txt` | Dependencies | Install with `pip install -r` |

## 🔑 Key Concepts

### Random Forest in 30 Seconds
- **What:** 100 decision trees vote on risk level
- **Input:** 10 health parameters
- **Output:** Risk level (0=Low, 1=Medium, 2=High) + confidence
- **Why:** Accurate, interpretable, handles multiple features

### System Flow
```
User Input → Flask API → Random Forest → Prediction → Results Display
```

## 🎯 API Endpoints

### GET `/`
- Returns: HTML frontend page
- Use: Open in browser

### POST `/predict`
- Input: JSON with 10 health parameters
- Output: `{prediction: 0/1/2, confidence: 0.0-1.0}`
- Example:
```json
{
  "HR_mean": 70.0,
  "HR_std": 3.2,
  "BP_sys": 120.0,
  "SpO2": 97.0,
  "Temp": 36.6,
  "Sleep_hours": 7.0,
  "Activity_level": 0.5,
  "prakriti_V": 0,
  "prakriti_P": 1,
  "prakriti_K": 0
}
```

## 📊 Health Parameters

| Parameter | Normal Range | What It Measures |
|-----------|-------------|------------------|
| HR_mean | 60-100 bpm | Average heart rate |
| HR_std | 0-5 | Heart rate variability |
| BP_sys | 90-120 mmHg | Systolic blood pressure |
| SpO2 | 95-100% | Blood oxygen saturation |
| Temp | 36.1-37.2°C | Body temperature |
| Sleep_hours | 7-9 hours | Daily sleep duration |
| Activity_level | -2 to +2 | Physical activity metric |
| Prakriti | V/P/K | Ayurvedic body type |

## 🐛 Troubleshooting

**Error: "Model not found"**
- Solution: Run `python train_model.py` first

**Error: "Invalid input"**
- Solution: Check JSON has all 10 required fields

**Server won't start**
- Solution: Check port 5000 is available, activate venv

**Predictions seem wrong**
- Note: Model uses synthetic data, may not reflect real-world patterns

## 📚 Next Steps

1. **Understand the code:** Read `PROJECT_ANALYSIS.md`
2. **Modify the model:** Edit `train_model.py`
3. **Customize UI:** Edit `index.html`
4. **Add features:** Extend `app.py` routes
5. **Use real data:** Integrate `preprocess.py`

## 🔗 Related Files

- Full analysis: `PROJECT_ANALYSIS.md`
- Setup guide: `README.md`
- Example input: `sample_input.json`
