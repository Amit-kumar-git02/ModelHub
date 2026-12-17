<p align="center">
  <img src="./assets/banner.png" alt="ModelHub banner" width="100%" />
</p>

<h1 align="center">ModelHub</h1>

<p align="center">
  <strong>A browser-based AutoML workspace for data profiling, model training, comparison, tuning, and export.</strong>
</p>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10-4f46e5?style=flat-square&logo=python&logoColor=white" alt="Python 3.10" /></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-0.100+-6366f1?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /></a>
  <a href="https://pycaret.org/"><img src="https://img.shields.io/badge/PyCaret-3.3-818cf8?style=flat-square" alt="PyCaret" /></a>
  <a href="https://optuna.org/"><img src="https://img.shields.io/badge/Optuna-3.5+-a78bfa?style=flat-square" alt="Optuna" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-Ready-c4b5fd?style=flat-square&logo=docker&logoColor=white" alt="Docker" /></a>
  <a href="https://github.com/Amit-kumar-git02/ModelHub/actions"><img src="https://img.shields.io/github/actions/workflow/status/Amit-kumar-git02/ModelHub/ci.yml?branch=main&style=flat-square&label=CI" alt="CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4f46e5?style=flat-square" alt="MIT License" /></a>
</p>

---

## Overview

ModelHub turns a tabular dataset into a deployable machine learning pipeline through a single browser interface. Upload a CSV, TSV, or Excel file, inspect the data, select a target, train and compare models, tune the strongest candidate, and export the resulting artifacts.

The application uses FastAPI for the server, PyCaret for model orchestration, Optuna for hyperparameter optimization, Plotly for interactive analysis, and a dependency-free HTML, CSS, and JavaScript frontend.

## Key Capabilities

- **Dataset profiling** — rows, columns, missing values, duplicate records, inferred types, and automated quality checks
- **Interactive exploration** — distribution, correlation, missing-data, target, and advanced analytical charts
- **Automated training** — classification and regression model comparison with cross-validation
- **Configurable preprocessing** — duplicate removal, outlier handling, normalization, collinearity removal, skew transformation, feature selection, polynomial features, and class balancing
- **Hyperparameter tuning** — Bayesian, random-search, and grid-search strategies
- **Evaluation diagnostics** — confusion matrices, ROC curves, precision-recall curves, residual plots, and feature importance
- **Artifact export** — finalized pipeline, leaderboard, and holdout predictions
- **Responsive interface** — dark and light themes with no frontend build step

## Quick Start

### Prerequisites

- Python 3.10
- `pip`
- Docker (optional)

### Local Installation

```bash
git clone https://github.com/Amit-kumar-git02/ModelHub.git
cd ModelHub

python -m venv .venv
source .venv/bin/activate
# On Windows PowerShell:
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python main.py
```

Open `http://localhost:7860` in your browser.

### Docker

```bash
docker build -t modelhub .
docker run --rm -p 7860:7860 modelhub
```

The application will be available at `http://localhost:7860`.

## Typical Workflow

1. **Upload** a CSV, TSV, or Excel dataset.
2. **Review** the profile, inferred column types, and data-quality insights.
3. **Select** the target column and confirm the inferred classification or regression task.
4. **Configure** preprocessing, test split, and cross-validation settings.
5. **Train** and compare the supported algorithms.
6. **Tune** the best candidate using the preferred search strategy.
7. **Export** the finalized pipeline, leaderboard, or predictions.

## Supported Models

ModelHub delegates model training to PyCaret and supports the algorithms available for the selected task.

| Task | Algorithms |
|:--|:--|
| Classification | Logistic Regression, K-Nearest Neighbors, Naive Bayes, Decision Tree, Random Forest, Extra Trees, Gradient Boosting, AdaBoost, XGBoost, LightGBM, CatBoost, SVM, Ridge Classifier, LDA, and QDA |
| Regression | Linear Regression, Lasso, Ridge, Elastic Net, Decision Tree, Random Forest, Extra Trees, Gradient Boosting, AdaBoost, XGBoost, LightGBM, CatBoost, SVR, KNN, Huber, and Passive Aggressive |

Available algorithms may vary with the installed dependency versions and dataset characteristics.

## Architecture

```mermaid
flowchart LR
    Browser["Browser UI"] -->|"HTTP / JSON"| API["FastAPI Application"]
    API --> Data["Data and Profiling"]
    API --> Explore["Exploration"]
    API --> Build["Training and Tuning"]
    API --> Export["Artifact Export"]
    Build --> PyCaret["PyCaret"]
    PyCaret --> sklearn["scikit-learn"]
    PyCaret --> boosters["XGBoost / LightGBM / CatBoost"]
    Build --> Optuna["Optuna"]
    Explore --> Plotly["Plotly"]
```

The application is organized into route modules for data ingestion, exploration, model building, and export. Shared helpers and session state live under `app/`, while the browser interface is served from `static/`.

## Project Structure

```text
ModelHub/
├── .github/workflows/ci.yml
├── app/
│   ├── routes/
│   │   ├── data.py
│   │   ├── explore.py
│   │   ├── build.py
│   │   └── export.py
│   ├── helpers.py
│   └── state.py
├── static/
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
├── assets/
├── main.py
├── requirements.txt
├── Dockerfile
└── LICENSE
```

## API Surface

The server exposes endpoints for the complete browser workflow:

| Area | Routes |
|:--|:--|
| Application | `GET /` |
| Data | `POST /api/upload`, `POST /api/target` |
| Exploration | `POST /api/explore/*` |
| Training | `POST /api/train`, `POST /api/compare`, `POST /api/tune` |
| Export | `GET /api/export/pipeline`, `GET /api/export/leaderboard`, `GET /api/export/predictions`, `GET /api/summary` |

FastAPI also provides interactive API documentation at:

- Swagger UI: `http://localhost:7860/docs`
- ReDoc: `http://localhost:7860/redoc`

## Development

### Validate Imports

```bash
python -c "from main import app; print('Server module OK')"
```

### Run the CI Checks Locally

```bash
python -m compileall -q main.py app
python -c "from main import app; assert '/api/upload' in [r.path for r in app.routes]"
```

The GitHub Actions workflow validates imports, checks required routes, builds the Docker image, starts the container, and performs a smoke test.

## Configuration

ModelHub currently runs with defaults suitable for local development:

- Host: `0.0.0.0`
- Port: `7860`
- Static files: `static/`
- Session state: in-memory process state

For production deployments, place the application behind a secure reverse proxy and configure persistence, authentication, upload limits, and process management as required by your environment.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make and validate your changes.
4. Open a pull request with a clear description and test notes.

Please report bugs and propose enhancements through the [issue tracker](https://github.com/Amit-kumar-git02/ModelHub/issues).

## License

Distributed under the [MIT License](LICENSE).
