# Internalization

[Open the app](https://abnadas83ssk.github.io/Internalization/)

Open 1–3 registered image planes, or select up to three separate single-plane files. Images are processed locally in the browser. No image upload is required.

## Image assignment

1. Open an image and choose a series or scene when available. Check thumbnails for matching fields, time points, and focal planes.
2. Set **膜 ROI 用** to the membrane marker (FM, Vivid Fluor, propidium iodide / PI) and **測定用** to the signal of interest. One plane may serve both roles. Check µm/px before starting.
3. Use the overlay (magenta marker, green signal) to check registration. The marker drives orientation, segmentation, and PM tracing. Only the measurement plane contributes intensity values and particle signal. Display gain does not alter measurements. CSV files include the selected series and plane labels.

## Input

- Zeiss CZI, uncompressed single-tile Gray8 / Gray16, with the full-resolution reader adapted from [LPIC](https://github.com/ABNADas83SSk/CellReview).
- Leica LIF v1/v2 with integer channels in native memory blocks. Choose a series, or combine 2–3 compatible single-plane series if they share the same field.
- Standard strip-based TIFF / TIF, grayscale or RGB, uncompressed, LZW, Deflate, or PackBits. BigTIFF and JPEG compression are unsupported.

Use square pixels, matching dimensions, and aligned images. No automatic inter-channel registration is performed. Enter the calibrated pixel size manually if missing. TIFF and CZI are limited to 1 GiB per file. Large images may exceed browser memory.

## Measurements

- **Intensity ratio** measures mean intracellular fluorescence divided by the arithmetic mean of upper and lower PM fluorescence. This single-frame index is not a kinetic rate. Review cell boundaries and drag the corner handles as needed.
- **Particle analysis** reports counts, area (µm²), equivalent circular diameter (µm), and intensity. Enter lower and upper area limits and recalculate. Click a missed particle within the intracellular mask to measure a locally thresholded ROI. Out-of-range manual ROIs require explicit selection. Check edge flags and merged objects before export.
- **Shift + click** a cell to remove it from or restore it to the shared selection. Export selected data as CSV and overlays as PNG.

## References

- [Yoshinari, Toda & Takano (2021), Biology of the Cell](https://doi.org/10.1111/boc.202000106)
- [Yoshinari et al. (2019), The Plant Cell](https://pmc.ncbi.nlm.nih.gov/articles/PMC6446798/)
