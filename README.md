# Internalization

[Open the app](https://abnadas83ssk.github.io/Internalization/)

Analyze calibrated, uncompressed, single-plane and single-tile grayscale CZI images (8 or 16 bit, square pixels). Images are processed locally in the browser.

- **Intensity ratio** measures mean intracellular fluorescence divided by the arithmetic mean of upper and lower PM fluorescence. This single-frame index is not a kinetic rate. Review cell boundaries and drag the corner handles as needed.
- **Particle analysis** reports counts, area (µm²), equivalent circular diameter (µm), and intensity. Enter lower and upper area limits and recalculate. Click a missed particle within the intracellular mask to measure a locally thresholded ROI. Out-of-range manual ROIs require explicit selection. Check edge flags and merged objects before export.
- **Shift + click** a cell to remove it from or restore it to the shared selection. Export selected data as CSV and overlays as PNG.

## References

- [Yoshinari, Toda & Takano (2021), Biology of the Cell](https://doi.org/10.1111/boc.202000106)
- [Yoshinari et al. (2019), The Plant Cell](https://pmc.ncbi.nlm.nih.gov/articles/PMC6446798/)
