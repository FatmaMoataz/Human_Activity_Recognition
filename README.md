# Human Activity Recognition using Random Forest

This project applies **Machine Learning** to classify human activities using sensor data from the **HAR dataset**.  
The model is trained with a **Random Forest Classifier** and evaluated using multiple performance metrics.


## 🚀 Project Workflow
1. Load and preprocess the dataset (`har_data.csv`).
2. Split the data into **train/test sets**.
3. Train a **Random Forest Classifier**.
4. Evaluate the model with:
   - Accuracy
   - Precision (macro)
   - Recall (macro)
   - F1 Score (macro)
5. Visualize results using a **Confusion Matrix Heatmap**.


## 📊 Results
- **Accuracy:** ~98.16%  
- **Precision (macro):** ~98.18%  
- **Recall (macro):** ~98.19%  
- **F1 Score (macro):** ~98.18%  


## 🔧 Requirements
Install dependencies before running the project:

```bash
pip install pandas scikit-learn seaborn matplotlib
```


## ▶️ Run the Project

```bash
python main.py
```
## 📷 Sample Output

-![Confusion Matrix](https://github.com/user-attachments/assets/f9a81140-4435-4b64-aa23-56cf07f5faa1)


## 📌 Notes

- The project can be extended with deep learning models (LSTM, CNN) for better performance.
- Dataset: [Human Activity Recognition (HAR)](https://www.kaggle.com/datasets/uciml/human-activity-recognition-with-smartphones)
