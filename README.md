# Supply Chain Data Analysis & Optimization

A GitHub-ready version of the Kaggle notebook, preserving the original analysis flow, code, narrative, outputs, visualizations, and dataset while replacing Kaggle-specific file paths with repository-relative paths.

## Project overview

This project explores a supply-chain dataset through preprocessing, descriptive analysis, correlation analysis, visualization, regression, and classification. The notebook studies stock levels, transportation costs, products, customers, routes, transportation modes, and route prediction.

## Repository structure

```text
supply-chain-optimization/
├── assets/                         # Plot images exported from notebook outputs
├── data/
│   └── supply_chain_data.csv       # Source dataset
├── supply_chain_optimization.ipynb # Main analysis notebook
├── requirements.txt                # Python dependencies
├── .gitignore
└── README.md
```

## Analysis workflow

1. **Pre-processing** — imports, descriptive statistics, missing values, duplicates, and column cleaning.
2. **Correlation analysis** — label encoding, correlation matrix, and pair plots.
3. **Data visualization** — products, customers, customer segments, routes, transportation modes, and route/mode relationships.
4. **Regression models** — stock-level and transportation-cost prediction.
5. **Classification** — K-Nearest Neighbors model for route classification and cross-validation.

## Selected notebook visuals

### Correlation matrix
![Correlation matrix](assets/cell_32.png)

### Product analysis
![Product analysis](assets/cell_48.png)

### Route analysis
![Route analysis](assets/cell_56.png)

### Transportation modes
![Transportation modes analysis](assets/cell_58.png)

### Stock-level regression
![Predicted vs actual stock levels](assets/cell_75.png)

### Transportation-cost regression
![Predicted vs actual transportation costs](assets/cell_82.png)

### KNN route classification
![KNN accuracy by K value](assets/cell_96.png)

## Run locally

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd supply-chain-optimization
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook supply_chain_optimization.ipynb
```

The notebook now loads the dataset with:

```python
MPSCData = pd.read_csv("data/supply_chain_data.csv")
```

so it works from the repository root without Kaggle's `/kaggle/input/...` directory.

## Dataset

The included `data/supply_chain_data.csv` is the dataset used by the notebook, so the repository is reproducible without an external download step.

## Notes

- Original notebook outputs are retained, so GitHub's notebook viewer shows the analysis and charts immediately.
- Static copies of notebook charts are stored in `assets/` for the README.
- Plotly visualizations remain embedded in the notebook where supported by GitHub's notebook rendering.
