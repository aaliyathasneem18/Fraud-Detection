# Fraud Detection

## Project overview
Train two baseline classifiers on imbalanced transaction data.

## Dataset
Included `data/fraud_transactions_demo.csv` is synthetic. For final work download the public Credit Card Fraud Detection dataset from Kaggle as suggested in the task brief, and preserve its source and terms.

**Important data note:** The included CSV is a synthetic practice dataset created for this starter package. It is not a real company's data and its results must not be presented as real-world findings. For the final internship submission, download the recommended public dataset, replace the starter CSV, rerun the notebook, and rewrite the observations based on the new outputs.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, scikit-learn where applicable.

## How to run
1. Install Python 3.10 or later.
2. Open a terminal in this project folder.
3. Install dependencies: `pip install -r requirements.txt`
4. Start Jupyter: `jupyter notebook`
5. Open the `.ipynb` file and run all cells from top to bottom.

## Analysis workflow
Class balance → amount/time EDA → stratified split → preprocessing/class weights → two classifiers → precision/recall/F1/AUC-ROC → confusion matrices/ROC → feature importance → scalability discussion.

## Files
- `*.ipynb` — annotated analysis notebook.
- `data/` — included synthetic starter data.
- `requirements.txt` — required Python packages.

## Limitations and next steps
The demo data is simulated and should not be used to claim real fraud detection performance. Consider threshold selection and the cost of false positives/negatives.

## Dataset source for final version
See the dataset source suggested in the Oasis Infobyte task brief and the links in this README. Keep the original dataset attribution and licence with your final project.
