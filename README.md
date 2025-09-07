# 🧭 AI Project: Intelligent Grid Navigation

## 📖 Overview
An intelligent agent that navigates a grid, avoids obstacles, and collects treasures efficiently.  
Uses **A*** search for pathfinding, **MLP** for decision making, and a **utility-based approach** to maximize outcomes.  
Also compares results with a Decision Tree classifier.

## ⚡ Features
- Pathfinding with A* algorithm (using heapq)
- Neural decision-making (MLP Classifier from scikit-learn)
- Decision Tree baseline for comparison
- Evaluation using Precision, Recall, F1, and Accuracy

## 🛠️ Requirements
- Python 3.x
- numpy
- pandas
- scikit-learn

Install dependencies with:
```bash
pip install -r requirements.txt
```

## 🚀 How to Run
1. Clone the repository or download the project files.  
2. Install the dependencies.  
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook "AI Project.ipynb"
   ```

## 📊 Example
- **Input**: Grid with treasures, obstacles, and empty spaces  
- **Output**:  
  - Optimal path highlighted  
  - Total treasure collected  
  - Evaluation metrics for decision-making models (MLP vs Decision Tree)
