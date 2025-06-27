# Cost and Time Estimation – Sensor Data Collector

## Description  
This Jupyter Notebook performs cost and time estimation for a mobile app designed to collect data from user-selected sensors. The analysis uses **Function Point Analysis (FPA)** and the **COCOMO model** to estimate:  
- Software size in Function Points and LOC  
- Effort in person-months  
- Project duration and average team size  
- Development cost based on Swiss salary and licensing assumptions

---

## Features
- Calculates Function Points from clearly defined user interactions and data flows
- Converts FPs to estimated Lines of Code (LOC) based on language-specific metrics
- Uses the basic COCOMO model (semi-detached) to compute:
  - Effort (person-months)
  - Duration (months)
  - Average team size
- Estimates cost using configurable salary, licensing, and miscellaneous expenses
- Saves output directly inside the notebook for easy viewing on GitLab

---

## File Structure
```bash
4-cost-and-time-estimation/
├── Cost_Time_Estimation.ipynb   # Jupyter Notebook with calculations and saved output
└── README.md                    # This documentation file
```

---

## Requirements
- Python 3.x
- Jupyter Notebook

---

## Installation

1. Clone your repository:
   ```bash
   git clone https://gitlab.fhnw.ch/<your-project-path>.git
   ```

2. Navigate into the exercise folder:
   ```bash
   cd Exercise\\ 4
   ```

3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```

---

## Usage

Open the notebook:

```bash
Cost_Time_Estimation.ipynb
```

Then:
- Run all cells (Kernel → Restart & Run All)
- Review the printed outputs for Function Point totals, effort, cost, and duration.

Example output:
```
Total Function Points: 43
Estimated Lines of Code (LOC): 2279
Estimated Effort: 8.34 person-months
Estimated Duration: 5.60 months
Average Team Size: 1.49 developers
Estimated Total Cost: CHF 71,703.68
```

---

## Author
Agata Krzyżaniak  