# DS-SWIN — Early Brain Tumor Detection Showcase

Interactive project website presenting **DS-SWIN**, a lightweight deep learning framework for early-stage brain tumor detection from MRI scans without requiring massive training datasets.

**Live Site:** [shreyanshx95.github.io/brain-tumor-detection.github.io](https://shreyanshx95.github.io/brain-tumor-detection.github.io/)

---

## Methodology Pipeline

1. **Dynamic Spectrum (DS):** Analyzes MRI pixel intensity to highlight candidate tumor regions of interest (ROIs).
2. **EDWIN Algorithm (Expanding Dynamic-Window):** Adaptively expands and refines the detected ROI to reduce false negatives.
3. **Swin Transformer:** Extracts multi-scale hierarchical features via shifted window attention.
4. **CNN Verification:** Lightweight convolutional verifier confirming tumor presence for final classification.

**Reported Benchmarks:** `97.25%` accuracy · `0.16s` inference time per image.

---

## Related Repositories

- [`Early-Brain-Tumor-Detection`](https://github.com/ShreyanshX95/Early-Brain-Tumor-Detection) — Dynamic spectrum preprocessing scripts
- [`EDWIN`](https://github.com/ShreyanshX95/EDWIN) — `DESwinTransformer` evaluation notebook

---

## Author

**Shreyansh Kumar Basotia** · KIIT University · [basotiaco.com](https://basotiaco.com/)
