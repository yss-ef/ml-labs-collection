# Machine Learning Lab

`machine-learning-lab` hosts practical implementations, predictive modeling pipelines, and applied machine learning projects developed for the Machine Learning and Data Science curriculum at Mundiapolis University.

The repository organizes foundational algorithmic labs alongside end-to-end applied projects covering supervised classification, regression optimization, unsupervised clustering, and interactive web deployment.

---

## Laboratory & Project Overview

The table below summarizes each laboratory module and applied project along with its primary deliverables and entry points.

| Module | Category | Core Methodology | Primary Deliverables | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **[01-basic-exercises](./labs/01-basic-exercises)** | Algorithmic Lab | Preprocessing foundations, K-Nearest Neighbors, Decision Tree basics | Standalone Python exercise scripts | [README](./labs/01-basic-exercises/README.md) |
| **[02-regression](./labs/02-regression)** | Algorithmic Lab | Analytical Ordinary Least Squares (OLS) and vectorized Gradient Descent optimization | Convergence curves and regression scripts | [README](./labs/02-regression/README.md) |
| **[03-clustering](./labs/03-clustering)** | Algorithmic Lab | Unsupervised benchmark comparison: K-Means, Hierarchical (CAH), and DBSCAN density clustering | Multi-model clustering notebooks | [README](./labs/03-clustering/README.md) |
| **[04-course-labs](./labs/04-course-labs)** | Course Lab | Supervised and unsupervised course modules and mini-project notebooks | Multi-dataset lab notebooks | [README](./labs/04-course-labs/README.md) |
| **[01-ecommerce-segmentation](./projects/01-ecommerce-segmentation)** | Business Project | Customer segmentation, K-Means clustering, Agglomerative Hierarchical Clustering (Ward linkage), Elbow heuristic | Behavioral segments, dendrograms, and slide deck | [Notebook](./projects/01-ecommerce-segmentation/customer-segmentation.ipynb) |
| **[02-telecom-churn](./projects/02-telecom-churn)** | Business Project | Supervised churn classification, feature correlation heatmaps, class probability scoring | Churn predictor and executive report | [Notebook](./projects/02-telecom-churn/telecom-churn-prediction.ipynb) |
| **[03-student-success](./projects/03-student-success)** | Capstone Project | Academic risk factor discovery, Random Forest feature importance, PCA, interactive Flask decision tool | Analysis notebook and predictive Flask web app | [Notebook](./projects/03-student-success/student-success-analysis.ipynb)<br>[App](./projects/03-student-success/web-app/app.py) |

---

## Repository Structure

The repository is organized into shared raw datasets, numbered laboratory modules, and applied projects:

```text
machine-learning-lab/
├── data/
│   └── raw/                                # Shared CSV and Excel datasets used across labs
├── labs/
│   ├── 01-basic-exercises/                 # Preprocessing, KNN, and Decision Tree scripts
│   ├── 02-regression/                      # OLS analytical regression and gradient descent
│   ├── 03-clustering/                      # K-Means, Hierarchical, DBSCAN, and comparison notebooks
│   └── 04-course-labs/                     # Supervised and unsupervised course notebooks
├── projects/
│   ├── 01-ecommerce-segmentation/          # Customer segmentation notebook, plots, and report
│   ├── 02-telecom-churn/                   # Telecom churn prediction notebook and report
│   └── 03-student-success/                 # Student performance analysis and Flask web app
├── requirements.txt                        # Core Python dependencies
├── README.md                               # Repository overview and running instructions
└── LICENSE                                 # MIT License
```

---

## General Running Instructions

Follow the steps below to configure a local Python environment and execute the notebooks, scripts, or web application.

### Prerequisites

- **Python:** 3.10 or higher
- **Git**
- **Virtual Environment Tooling:** `venv`

### Setup and Environment

1. **Clone the repository:**
   ```bash
   git clone git@github.com:ind4x/machine-learning-lab.git
   cd machine-learning-lab
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

### Executing Modules

#### Jupyter Notebooks

Launch Jupyter from the repository root and navigate to any notebook under `labs/` or `projects/`:

```bash
jupyter notebook
```

#### Python Lab Scripts

Run standalone scripts from their respective lab directory so relative dataset paths resolve properly:

```bash
cd labs/02-regression
python3 gradient-descent.py
```

#### Interactive Student Success Web App

Install the web application dependencies and start the Flask server:

```bash
cd projects/03-student-success/web-app
pip install -r requirements.txt
python3 app.py
```

Open `http://127.0.0.1:5000` in a web browser.

---

## Technology Stack

The repository relies on the following core Python libraries and frameworks:

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python 3.10+ | Core scripting, modeling, and web backend |
| **Data Engineering** | NumPy, Pandas, OpenPyXL | Numerical arrays, tabular manipulation, and Excel ingestion |
| **Machine Learning** | Scikit-learn, SciPy | Classification, regression, clustering, PCA, and linkage trees |
| **Data Visualization** | Matplotlib, Seaborn | Exploratory plots, dendrograms, and convergence graphs |
| **Notebooks & Web** | Jupyter, Flask | Interactive experimentation and predictive web interface |

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
