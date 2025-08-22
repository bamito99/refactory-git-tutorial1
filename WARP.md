# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a Python-based machine learning project focused on introductory ML concepts and refactoring practices. The repository appears to be in its initial setup phase.

## Development Environment Setup

### Initial Setup
```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows PowerShell)
.\venv\Scripts\Activate.ps1

# Install dependencies (once requirements.txt exists)
pip install -r requirements.txt
```

### Common Development Commands

Since this appears to be a Python ML project, here are the expected common commands:

#### Testing
```powershell
# Run all tests
pytest

# Run specific test file
pytest tests/test_filename.py

# Run tests with coverage
pytest --cov=src tests/

# Run single test function
pytest tests/test_filename.py::test_function_name
```

#### Code Quality
```powershell
# Format code with black
black src/ tests/

# Lint with flake8
flake8 src/ tests/

# Type checking with mypy
mypy src/

# Sort imports
isort src/ tests/
```

#### Jupyter Notebooks
```powershell
# Start Jupyter Lab
jupyter lab

# Start Jupyter Notebook
jupyter notebook

# Convert notebook to Python script
jupyter nbconvert --to script notebook.ipynb
```

#### ML Model Operations
```powershell
# Train model (typical pattern)
python src/train.py

# Run inference
python src/predict.py

# Evaluate model
python src/evaluate.py
```

## Expected Project Architecture

Based on the project path and ML focus, the anticipated structure would be:

### Core Components
- **Data Pipeline**: Scripts for data loading, preprocessing, and feature engineering
- **Model Training**: Training scripts, model definitions, and hyperparameter tuning
- **Evaluation**: Model evaluation metrics, validation, and testing frameworks
- **Utilities**: Common helper functions, configuration management, and logging

### Typical Directory Structure
```
├── src/                    # Main source code
│   ├── data/              # Data processing modules
│   ├── models/            # Model definitions and training
│   ├── features/          # Feature engineering
│   └── utils/             # Utility functions
├── tests/                 # Unit and integration tests
├── notebooks/             # Jupyter notebooks for exploration
├── data/                  # Raw and processed data
├── models/                # Trained model artifacts
├── config/                # Configuration files
└── scripts/               # Automation and deployment scripts
```

### Key Integration Points
- **Data Flow**: Raw data → preprocessing → feature engineering → model training → evaluation
- **Configuration**: Centralized config management for experiments and hyperparameters
- **Model Versioning**: Track model versions, parameters, and performance metrics
- **Experiment Tracking**: Log experiments, metrics, and artifacts for reproducibility

## Development Workflow

### For ML Experiments
1. Start with exploratory data analysis in notebooks
2. Extract reusable code into src/ modules
3. Create reproducible training scripts
4. Implement proper evaluation and testing
5. Version control data, code, and model artifacts

### Code Organization Principles
- Separate data processing, model training, and evaluation logic
- Use configuration files for hyperparameters and paths
- Implement proper logging for debugging and monitoring
- Follow scikit-learn API patterns where applicable
- Ensure reproducibility with random seeds and version pinning

## Dependencies Management

Expected key dependencies for ML projects:
- **Core ML**: scikit-learn, pandas, numpy
- **Deep Learning**: tensorflow/pytorch (if applicable)
- **Visualization**: matplotlib, seaborn, plotly
- **Jupyter**: jupyter, ipykernel
- **Development**: pytest, black, flake8, mypy, isort

## Environment Considerations

- Use virtual environments to isolate dependencies
- Pin package versions for reproducibility
- Consider using conda for complex scientific computing dependencies
- Document Python version requirements
- Use environment variables for sensitive configuration
