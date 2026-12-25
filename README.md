# Earthquake Localization

Final project notebook and selected prediction CSV for MATH482.

The notebook learns travel times directly from hypocentre and station geometry, then compares gradient-based inversion with an amortised neural inverse.

## Reproduction

Install PyTorch, NumPy, pandas, Matplotlib and IPython. Obtain the official dataset from the [competition](https://www.kaggle.com/competitions/math482-earthquake-location-2026/data). Place the competition ZIP beside the notebook or set `MATH482_HW5_DATA` to its path. Run all cells in order. CUDA is recommended; full training and spatial validation can take several hours.

The notebook writes a reproduced CSV. The included submission is the renamed output of the verified run. Other hardware may introduce numerical variation.

Competition training data and AI conversation PDFs are not included.
