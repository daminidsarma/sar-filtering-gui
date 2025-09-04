# Smoothening Filters for SAR Imagery — GUI-Based Tool

A reproducible, GUI-driven toolkit for **speckle reduction** in **SAR imagery**. The project demonstrates and compares multiple classical and advanced smoothening filters with quantitative metrics, enabling rapid visual inspection and objective evaluation within a single workflow.

> Notebook included: `notebooks/GUI_SAR_Filters.ipynb` (uploaded).

---

## ✨ Key Features

- **Filters implemented** (configurable window sizes & parameters):
  - **Lee**, **Kuan**, **Frost**, **Kuwahara**
  - **Median / Mean** (baselines)
  - **Guided filter**
  - **Wavelet-based**
  - **EAWF** (Edge-Aware Wiener-like) and **EGF** (Edge-preserving Gaussian / Guided variants)
- **Metrics** for quantitative evaluation on user-chosen ROIs:
  - **ENL** (Equivalent Number of Looks), **MSE / RMSE**, **PSNR**, **SSIM** (where applicable)
- **Side-by-side previews** of original vs. filtered outputs
- **Batch mode** for evaluating multiple scenes in one go
- **Export** of filtered GeoTIFF/PNG and metrics CSV

---

## 📁 Repository Structure (suggested)

```
sar-filtering-gui/
├── notebooks/
│   └── GUI_SAR_Filters.ipynb      # Main GUI notebook (uploaded)
├── data/
│   ├── raw/                        # Input SAR scenes (e.g., Sentinel-1 GRD, GeoTIFF)
│   └── processed/                  # Filtered outputs (GeoTIFF/PNG)
├── src/
│   ├── filters/                    # Individual filter implementations
│   ├── metrics/                    # ENL, MSE, PSNR, SSIM utilities
│   └── gui/                        # Widgets / UI helpers
├── results/
│   ├── figures/                    # Before/after figures
│   └── reports/                    # Metrics CSV / summaries
├── requirements.txt
└── README.md
```

> Place your uploaded `GUI_SAR_Filters.ipynb` under `notebooks/`.

---

## 🛰️ Data Notes

- Recommended inputs: **Sentinel‑1 GRD** (VV/VH) or other SAR GeoTIFFs.  
- Preprocessing steps (optional but helpful): **Radiometric calibration**, **terrain correction**, and **linearization** (if your scenes are in dB).  
- The notebook expects single‑band inputs (per polarization). Multi‑band stacks can be split beforehand.

---

## ⚙️ Requirements

- Python **3.10+**
- Core libraries (extend as needed):
  ```txt
  jupyter
  numpy
  scipy
  pandas
  scikit-image
  scikit-learn
  opencv-python
  matplotlib
  rasterio
  tifffile
  pillow
  ipywidgets
  ```

> If you later provide a standalone app (e.g., Streamlit/PyQt), add `streamlit` or `pyqt5` to `requirements.txt` and a `run_app.py` entry point.

---

## ▶️ Quickstart

1) **Clone** the repo and open a terminal in the project root.  
2) (Optional) Create a virtual environment:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scriptsctivate
   # Linux/Mac
   source .venv/bin/activate
   ```
3) **Install** dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4) **Launch** the notebook:
   ```bash
   jupyter notebook
   # open notebooks/GUI_SAR_Filters.ipynb
   ```
5) **Load a SAR image** from `data/raw/`, pick a **filter** and **window size**, optionally draw/select **ROI(s)** for metrics.  
6) **Export** results to `data/processed/` and metrics to `results/reports/`.

---

## 📊 Metrics

- **ENL**: Higher is typically better in statistically homogeneous regions (indicates speckle suppression).  
- **MSE / RMSE / PSNR**: Pixel-wise fidelity vs. a reference (or surrogate).  
- **SSIM**: Structural similarity; helps detect oversmoothing that removes edges.  

> Choose ROIs carefully (homogeneous vs. edges) to balance speckle reduction and detail preservation.

---

## 🧱 Conventions

- Keep raw data immutable under `data/raw/`; write outputs to `data/processed/`.  
- Track experiments via a simple CSV (filter, params, ENL, SSIM, etc.) in `results/reports/metrics.csv`.  
- Use **Git LFS** for large GeoTIFFs if needed.

---

## 🤝 Contributing

Issues and PRs are welcome. Please attach example patches and short before/after figures for new filters.

---

## 📜 License

Add a `LICENSE` file (e.g., MIT) to clarify reuse.

---

## 🧾 Citation

If you use this work in research, please cite:

> Sarma, D. (2025). *Smoothening Filters for SAR Imagery — GUI-Based Tool*. GitHub repository.
