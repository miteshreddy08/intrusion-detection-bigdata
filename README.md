# 🛡️ Network Intrusion Detection using Big Data & Machine Learning

A scalable, end-to-end **network intrusion detection system (NIDS)** built on **Apache Spark**. It ingests millions of network-traffic records, engineers features at scale, and trains multiple distributed ML models to classify connections as **normal** or **malicious** — achieving over **99% accuracy** on the UNSW-NB15 benchmark dataset.

<p align="left">
  <img src="https://img.shields.io/badge/Apache%20Spark-PySpark-E25A1C?logo=apachespark&logoColor=white" alt="PySpark">
  <img src="https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white" alt="Python 3.10">
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Tableau-Dashboards-E97627?logo=tableau&logoColor=white" alt="Tableau">
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white" alt="Docker">
</p>

---

## 📊 Key Results

Four distributed classifiers were trained and compared on the full dataset. **Gradient Boosted Trees** and **Random Forest** led the pack, both exceeding 99.2% accuracy with near-perfect AUC.

| Model                    | Accuracy   | F1 Score  | Precision | Recall    | AUC       |
| ------------------------ | ---------- | --------- | --------- | --------- | --------- |
| Logistic Regression      | 98.66%     | 0.9867    | 0.9869    | 0.9866    | 0.9979    |
| Decision Tree            | 98.98%     | 0.9897    | 0.9897    | 0.9898    | 0.9985    |
| Random Forest            | 99.23%     | 0.9923    | 0.9923    | 0.9923    | 0.9996    |
| **Gradient Boosted Trees** | **99.24%** | **0.9924** | **0.9924** | **0.9924** | **0.9996** |

> 🏆 **Best model:** Gradient Boosted Trees — 99.24% accuracy, 0.9996 AUC.

---

## ⚡ Scalability

Training time was profiled across increasing dataset sizes to demonstrate that the pipeline scales near-linearly on Spark:

| Dataset Size | Training Time |
| ------------ | ------------- |
| 100K rows    | ~3.2 s        |
| 500K rows    | ~13.1 s       |
| Full (2.5M+) | ~29.8 s       |

---

## 🧱 Architecture & Workflow

```
Raw traffic (UNSW-NB15)
        │
        ▼
1. Data Ingestion & Cleaning      →  load, validate schema, handle nulls
        │
        ▼
2. Feature Engineering            →  encode, scale, assemble feature vectors
        │
        ▼
3. Model Training                 →  LR · Decision Tree · Random Forest · GBT
        │
        ▼
4. Evaluation & Scalability       →  metrics, model comparison, timing
        │
        ▼
5. Tableau Dashboards             →  visual analytics on results
```

---

## 📁 Project Structure

```
intrusion-detection-bigdata/
├── notebooks/                  # Run these in order (1 → 4)
│   ├── 1_data_ingestion.ipynb
│   ├── 2_feature_engineering.ipynb
│   ├── 3_model_training.ipynb
│   ├── 4_evaluation.ipynb
│   └── spark_start.py          # Spark session bootstrap helper
├── scripts/
│   ├── run_pipeline.py         # Pipeline entry point
│   ├── performance_profiler.py # Scalability / timing profiler
│   └── setup_environment.sh    # Environment setup helper
├── config/
│   ├── spark_config.yaml       # Executor/driver memory, shuffle partitions
│   └── tableau_config.json     # Dashboard configuration
├── data/
│   ├── samples/                # Small sample of UNSW-NB15 for quick testing
│   ├── schemas/                # Dataset schema definition
│   └── DATASET_SOURCE.md       # Where to download the full dataset
├── tableau/
│   └── csv_exports/            # Aggregated results for Tableau
│       ├── model_results.csv
│       ├── attack_distribution.csv
│       └── scalability.csv
├── tests/
│   └── test_pipeline.py        # Pipeline tests
├── environment.yml             # Conda environment
├── Dockerfile                  # Containerized runtime
└── README.md
```

---

## 🗃️ Dataset

This project uses the **[UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset)** dataset, created by the Australian Centre for Cyber Security (ACCS), UNSW Canberra.

- **Records:** 2.5 million+ network flows
- **Features:** 49 (protocol, duration, packet statistics, behavioral indicators)
- **Target:** `label_binary` (0 = normal, 1 = attack)
- **Attack categories:** Exploits, Generic, DoS, Fuzzers, Reconnaissance, Analysis, Backdoors, Shellcode, Worms

> ⚠️ The full dataset is **not included** in this repo due to size. A small sample lives in `data/samples/`. Download the complete dataset from the [official UNSW-NB15 page](https://research.unsw.edu.au/projects/unsw-nb15-dataset) — see `data/DATASET_SOURCE.md` for details.

---

## 🧰 Tech Stack

- **Apache Spark (PySpark)** — distributed data processing & ML (MLlib)
- **Python 3.10**
- **pandas** — lightweight data handling
- **matplotlib / seaborn** — plotting
- **Jupyter** — interactive notebooks
- **Tableau** — analytics dashboards
- **Docker** — reproducible runtime

---

## 🚀 Getting Started

### Option 1 — Conda (recommended)

```bash
# Clone the repo
git clone https://github.com/miteshreddy08/intrusion-detection-bigdata.git
cd intrusion-detection-bigdata

# Create and activate the environment
conda env create -f environment.yml
conda activate intrusion-detection

# Launch Jupyter
jupyter notebook
```

### Option 2 — Docker

```bash
docker build -t intrusion-detection .
docker run -it -p 8888:8888 intrusion-detection
```

---

## ▶️ Running the Pipeline

1. Download the UNSW-NB15 dataset (see [Dataset](#️-dataset)) and place it where the ingestion notebook expects it.
2. Open the notebooks and **run them in order**:

   ```
   1_data_ingestion.ipynb  →  2_feature_engineering.ipynb  →  3_model_training.ipynb  →  4_evaluation.ipynb
   ```

3. (Optional) Profile scalability across dataset sizes:

   ```bash
   python scripts/performance_profiler.py
   ```

Spark resources (executor/driver memory, shuffle partitions) can be tuned in `config/spark_config.yaml`.

---

## 📈 Tableau Dashboards

Aggregated results are exported to `tableau/csv_exports/` and visualized in Tableau:

- **`model_results.csv`** — model comparison across all metrics
- **`attack_distribution.csv`** — breakdown of attack categories vs. normal traffic
- **`scalability.csv`** — training time vs. dataset size

Connect Tableau to these CSVs to reproduce the analytics dashboards.

---

## 🧪 Testing

```bash
pytest tests/
```

---

## 📜 License

This project is intended for educational and research purposes. The UNSW-NB15 dataset is subject to its own [terms of use](https://research.unsw.edu.au/projects/unsw-nb15-dataset).
