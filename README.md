# Iris Species Classification using Decision Trees

This project demonstrates how to build a machine learning model to classify Iris flowers into three species: **Setosa**, **Versicolor**, and **Virginica** using Scikit-Learn.

## 📊 Dataset Summary
The Iris dataset is a classic in machine learning. It contains 150 records with 4 features each:
1. Sepal Length (cm)
2. Sepal Width (cm)
3. Petal Length (cm)
4. Petal Width (cm)

## ⚙️ Project Workflow
- **Data Preprocessing**: Loading data into Pandas, handling categorical labels, and splitting into 70% Training / 30% Testing sets.
- **Exploratory Analysis**: Basic statistical summary of the features.
- **Model Training**: Implementing a `DecisionTreeClassifier` with a fixed `random_state` for reproducibility.
- **Evaluation**: The model achieves an accuracy of **95.56%**.
- **Visualization**: A high-resolution tree plot is generated to show the decision-making logic.

## 🚀 How to Run
1. Ensure you have `scikit-learn`, `pandas`, and `matplotlib` installed.
2. Open the notebook in Google Colab or a local Jupyter environment.
3. Run all cells to see the data processing, training, and final visualization.

## 📁 File Structure
- `Iris_Decision_Tree.ipynb`: The main notebook containing all code and explanations.
- `README.md`: Project documentation.
