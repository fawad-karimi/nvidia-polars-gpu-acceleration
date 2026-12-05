# Polars GPU Engine Introduction

[![NVIDIA](https://img.shields.io/badge/NVIDIA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://www.nvidia.com/)
[![Polars](https://img.shields.io/badge/Polars-3E8EFF?style=for-the-badge&logo=polars&logoColor=white)](https://pola.rs/)
[![RAPIDS cuDF](https://img.shields.io/badge/RAPIDS_cuDF-76B900?style=for-the-badge&logo=rapids&logoColor=white)](https://rapids.ai/)
[![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)](https://docs.pola.rs/user-guide/sql/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)

A hands-on introduction to the **Polars GPU Engine** powered by **NVIDIA RAPIDS cuDF**. This notebook demonstrates how to accelerate Polars DataFrame operations on NVIDIA GPUs for 10-100+ GB datasets with just a single line of code.

## 📋 Overview

Starting with Polars v1.3, you can leverage NVIDIA GPUs for dramatically faster data processing through the GPU engine (built on RAPIDS cuDF). The integration is seamless—simply pass `engine="gpu"` to the `collect()` operation in Polars' Lazy API.

### Key Features

- 🚀 **Drop-in acceleration** - Add `engine="gpu"` to any LazyFrame collect
- 🔄 **Graceful CPU fallback** - Unsupported operations automatically fall back to CPU
- 🔧 **Polars optimizer integration** - Full query optimization on GPU
- 📊 **Ecosystem compatibility** - Results are standard Polars DataFrames
- 💾 **Memory efficient** - Designed for 10-100+ GB datasets on a single GPU

## 📓 Notebook Contents

| Section | Description |
|---------|-------------|
| **Setup** | Installation of Polars GPU engine via `pip install polars[gpu] --extra-index-url=https://pypi.nvidia.com` |
| **First GPU Operation** | Simple aggregation with `engine="gpu"` |
| **Complex Analysis** | Group-by, sort, and join operations showing 10-30x speedups |
| **Polars SQL Interface** | Using SQL queries with GPU acceleration |
| **Profiling** | Understanding when GPU helps (compute-bound vs I/O-bound) |
| **Interoperability** | Mixing CPU/GPU operations and plotting results |
| **Multi-dataset Joins** | Joining transaction data with weather data across CPU/GPU |
| **Fallback Behavior** | Graceful CPU fallback for unsupported operations |

## 🚀 Quick Start

### Prerequisites

- NVIDIA GPU with CUDA support
- Python 3.9+
- CUDA 11.8+ or 12.x

### Installation

```bash
# Install Polars with GPU support
pip install polars[gpu] --extra-index-url=https://pypi.nvidia.com

# Optional: visualization dependencies
pip install hvplot holoviews jupyter_bokeh
```

### Basic Usage

```python
import polars as pl

# Create a LazyFrame (no computation yet)
lf = pl.scan_parquet("large_dataset.parquet")

# Build your query lazily
query = lf.group_by("category").agg(pl.col("value").sum()).sort("value", descending=True)

# Execute on GPU - just add engine="gpu"!
result = query.collect(engine="gpu")
```

### Advanced Configuration

```python
# More control with GPUEngine object
gpu_engine = pl.GPUEngine(
    device=0,              # GPU device index
    raise_on_fail=False,   # Graceful CPU fallback (default)
)

result = query.collect(engine=gpu_engine)
```

## 📊 Performance Highlights

From the notebook benchmarks on a ~22GB dataset (NVIDIA RTX A500):

| Operation | CPU Time | GPU Time | Speedup |
|-----------|----------|----------|---------|
| Group-by + Sum + Sort (Top 5) | 1.14s | 0.33s | **3.5x** |
| Group-by + Mean (by category/year/month) | 1.9s | 0.56s | **3.4x** |
| Join + Group-by + Sort | 2.4s | 0.73s | **3.3x** |
| SQL Query (same as above) | 0.74s | 0.21s | **3.5x** |

> ⚡ *Speedups are most pronounced for compute-heavy operations. I/O-bound queries see less benefit.*

## 📁 Repository Structure

```
nvidia-polars-gpu-acceleration/
├── cuda_intro.ipynb          # Main tutorial notebook
├── transactions.parquet      # ~22GB financial transactions dataset (not tracked)
├── rainfall_data_2010_2020.csv  # Weather dataset for join demo
├── .gitignore                # Excludes data files, checkpoints, cache
└── README.md                 # This file
```

## 🔗 Resources

- [Polars GPU Engine Documentation](https://docs.pola.rs/user-guide/engine/gpu/)
- [RAPIDS cuDF](https://rapids.ai/cudf/)
- [NVIDIA PyPI Index](https://pypi.nvidia.com/)
- [Polars GitHub](https://github.com/pola-rs/polars)
- [Original Kaggle Dataset](https://www.kaggle.com/datasets/conorsully1/simulated-transactions)

## 📝 License

This notebook is for educational purposes. The transaction dataset is simulated financial data from Kaggle.

---

*Built with ❤️ using Polars + NVIDIA RAPIDS cuDF*