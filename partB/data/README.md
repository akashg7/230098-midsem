# Dataset Instructions

## Synthetic Learning-to-Rank Dataset

This dataset is **generated programmatically** in `task_2_1.ipynb`. No external data download is required.

### How to Generate
1. Run `task_2_1.ipynb` from top to bottom
2. The notebook will create three CSV files in this directory
3. All subsequent notebooks (task_2_2, task_2_3, task_3_1, task_3_2) load from these files

### Generated Files
- **train.csv** — 150 training documents (15 queries × 10 docs), with 10 feature columns + label + query_id
- **test.csv** — 50 test documents (5 queries × 10 docs), same format
- **w_true.csv** — The true weight vector used to generate relevance scores

### Dataset Specifications
- **Documents:** 200 total (20 queries × 10 documents each)
- **Features:** 10 continuous features (standard normal)
- **Labels:** 3-level ordinal (0=irrelevant, 1=partially relevant, 2=highly relevant)
- **Split:** 15 train queries (150 docs), 5 test queries (50 docs)
- **True function:** Linear relevance with Gaussian noise

### Additional Datasets
- `task_3_2.ipynb` generates a separate XOR-based dataset internally for the failure mode experiment

### Comparison to Paper's Dataset
The paper uses LETOR 3.0 benchmarks:
- OHSUMED: 106 queries, 16,140 documents, 45 features
- TD2003: Similar scale
- HP2003: Similar scale

Our dataset is intentionally smaller for CPU-friendly execution.
