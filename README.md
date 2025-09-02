# Alert Generating System (Random Forest)

This project implements an **alert generation system** that predicts whether an alert should be raised
based on session activity patterns and contextual features such as time, weather, and work type. 
It uses a **Random Forest Classifier** trained on structured session data.

## Highlights
- Feature engineering with one-hot encoding for categorical variables.  
- Random forest model for binary alert prediction.  
- Evaluation with accuracy, confusion matrix, and classification report.  
- Interactive demo with sample session input data.  

## Getting Started
```bash
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Run the system:
```bash
python Alert.py
```

## Repository Structure
```
.
├── Alert.py
├── alert_data.csv
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Citation
If you use or extend this work, please cite:
> Panda, M. (2025). Alert Generating System (Random Forest).

## License
MIT
