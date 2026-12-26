# Olist Delivery Delay

End-to-end machine learning pipeline to predict the probability that an e-commerce order will be delivered late at the exact moment payment is approved, leveraging data from the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

---

## Repository Structure

```bash
├── sql/
│   └── build_dataset.sql     # Relational joins & leakage-free features
├── notebooks/
│   └── eda.ipynb             # Exploratory analysis only
├── src/
│   └── olist_delay/
│       ├── __init__.py
│       ├── features.py       # Preprocessing & feature pipeline
│       ├── train.py          # Training, calibration & export
│       └── api.py            # FastAPI (/health, /predict) + Pydantic
├── artifacts/
│   └── model.joblib
├── tests/
│   └── test_api.py
├── Dockerfile
├── pyproject.toml
└── uv.lock
```