# bank-marketing-decision-tree
Decision tree classifier for the UCI Bank Marketing dataset: predicts customer term deposit purchase using Python, scikit-learn, and visualization of feature importances.
# Bank Marketing Decision Tree Classifier

This project implements a Decision Tree classifier using the [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) to predict whether a customer will purchase a product or service, based on demographic and behavioral data.

## Features

- Data preprocessing with pandas
- Categorical data encoding
- Train/Test split and model training with scikit-learn
- Feature importance analysis and visualization
- Model performance evaluation (accuracy, confusion matrix, classification report)
- Visualization of important features

## Project Structure

├── skillcraft1.py # Main Python script
├── image.png # Feature importance bar chart (sample result)
├── README.md # Project documentation

text

## How to Run

1. *Download the dataset:*  
   Get the CSV file (bank-full.csv) from the [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) and place it in your preferred directory.

2. *Install the requirements:*
pip install pandas scikit-learn matplotlib seaborn

text

3. *Edit the path as needed:*  
In the script, update the file path line to point to your CSV file location, e.g.:
df = pd.read_csv(r'C:/Users/DELL/OneDrive/Documents/bank/bank-full.csv', sep=';')

text

4. *Run the script:*
python skillcraft1.py

text

5. *View Results:*  
The script prints accuracy, confusion matrix, model report, and displays a bar chart of feature importances.

## Sample Output

![Top 10 Feature Importances](image.png)

## Requirements

- Python 3.7+
- pandas
- scikit-learn
- matplotlib
- seaborn

## Results and Insights

- The most important features for predicting product purchase are typically duration, balance, and month.
- Feature importance visualization can help you understand what drives predictive performance.

## Notes

- *Dataset license:* Please review the [UCI license and usage policy](https://archive.ics.uci.edu/ml/machine-learning-databases/00222/) before redistributing or publishing the data.
- Do not include or upload the entire dataset to your repository. Link users to UCI for downloads.

## Author

Your Name

## License

This project is licensed under the MIT License. See the LICENSE file for details.
