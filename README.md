# Wine Cultivar — Multi-Model Benchmark Suite

Food & Beverage QA: Side-by-side benchmark across linear, bagging, and boosting families on the Wine Cultivar dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`RandomForest`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.9722, f1=0.972 |
| RandomForest | accuracy=1.0, f1=1.0 |
| ExtraTrees | accuracy=1.0, f1=1.0 |
| HistGradientBoosting | accuracy=1.0, f1=1.0 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-03-25`) represent a synthetic retrospective demonstration timeline.
