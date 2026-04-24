# Assignment: Python Programming with Rasterio
## Worth: 40 Points

## Overview

`rasterio` is the standard Python library for reading, writing, and analyzing geospatial raster data. While geopandas handles vector data (points, lines, polygons with attributes), rasterio handles raster data — grids of pixels where each cell stores a numeric value representing something measured at that location: elevation, temperature, satellite reflectance, land cover class, etc.

In this assignment you will work with a real **Landsat 8** multispectral satellite scene stored in a public AWS S3 bucket. You will stream data directly from the cloud, explore raster metadata, calculate vegetation and water spectral indices, and reproject the data to a local coordinate system.

## Prerequisites

- Anaconda with the `geo37` environment
- The following libraries installed in `geo37`:
  - `rasterio` (version 1.3 or later recommended)
  - `pyproj` (version 3.x recommended)
  - `matplotlib` (already installed)
  - `numpy` (installed automatically with most scientific Python packages)

Install `rasterio` and `pyproj` via Anaconda Navigator (search in the `geo37` environment) or via the conda terminal: `conda activate geo37 && conda install -c conda-forge rasterio pyproj`

## Deliverables

Submit a Pull Request from a branch named `rasterio` → `master`. Your branch must contain:

| File | Points | Description |
|------|--------|-------------|
| `README.md` | 10 pts | Your answers to the questions below, written in this file |
| `screencap_mndwi.png` | 10 pts | Screenshot of the mNDWI overview plot |
| `screencap_ndvi_difference.png` | 10 pts | Screenshot of the NDVI difference plot (custom colormap) |
| `landsat.py` | 10 pts | Complete Python script from the tutorial |

---

## Instructions

Work through the tutorial at:

**[geohackweek.github.io/raster/04-workingwithrasters/](https://geohackweek.github.io/raster/04-workingwithrasters/)**

> **Note:** If the geohackweek link is unavailable, a cached version can usually be found at [earthdatascience.org/courses/use-data-open-source-python/intro-raster-data-python/](https://www.earthdatascience.org/courses/use-data-open-source-python/intro-raster-data-python/) which covers the same rasterio concepts.

Save all your Python code in a file named `landsat.py` as you work through the tutorial.

---

## Questions

Answer the following questions directly in this `README.md` file. Edit the file and write your answers below each question, then commit your changes.

### Question 1 — rasterio profile
After opening the Landsat raster with `rasterio.open()`, print `src.profile`. What Python `type` is `src.profile`?

**Answer:** 

### Question 2 — profile key-value pairs
List the key-value pairs in `src.profile` and explain what each one means. For example: what does `crs` tell you? What does `transform` describe? What do `width` and `height` represent?

**Answer:**

### Question 3 — masking NoData values
Explain what the following line does and why it is necessary:
```python
thumbnail[thumbnail == 0] = np.nan
```

**Answer:**

### Question 4 — Cloud Optimized GeoTIFF (COG)
What is a COG and why would you use one instead of a regular GeoTIFF, especially when working with large files stored in cloud storage like AWS S3?

**Answer:**

### Question 5 — Decimation
What is decimation in the context of raster data? How does rasterio use it to efficiently read overview (reduced-resolution) versions of large rasters?

**Answer:**

### Question 6 — Calculate mNDWI (Independent Task)

The tutorial walks you through calculating NDVI (Normalized Difference Vegetation Index):

`NDVI = (NIR - Red) / (NIR + Red)`

For Landsat 8, Red = Band 4, NIR = Band 5.

Your task: write a function `calc_ndwi()` that calculates the **Modified Normalized Difference Water Index (mNDWI)**:

`mNDWI = (Green - SWIR) / (Green + SWIR)`

For Landsat 8, Green = Band 3, SWIR = Band 6.

Include `calc_ndwi()` in your `landsat.py` script.

**6a.** Paste your `calc_ndwi` function here:

```python
# paste your function here
```

**6b.** Take a screenshot of the overview showing the mNDWI result plotted as an image and save it as `screencap_mndwi.png`.

### Question 7 — pyproj
What is `pyproj` used for? Have you used another library in this course that can accomplish coordinate transformations? Name it and explain how its functionality compares.

**Answer:**

**Bonus:** Include code in `landsat.py` for projecting a point using a library other than `pyproj` (hint: geopandas can transform individual geometries too).

### Question 8 — Image coordinates vs. real-world coordinates
How can you use `rasterio` to translate between image pixel coordinates (row, column) and real-world geographic coordinates (latitude, longitude or projected X, Y)? Name the rasterio method and explain how it works.

**Answer:**

### Question 9 — Custom NDVI difference visualization (Independent Task)

The tutorial produces a 1×3 subplot showing the NDVI difference. Modify the code to produce a **single standalone plot** (not a subplot) of the NDVI difference with:
- A colormap that was NOT used anywhere in the tutorial (see [matplotlib colormap reference](https://matplotlib.org/stable/gallery/color/colormap_reference.html))
- A colorbar legend

Include the modified code in `landsat.py` and take a screenshot of the output. Save it as `screencap_ndvi_difference.png`.

What colormap did you choose and why?

**Answer:**

### Question 10 — Reprojection
Reproject the Landsat scene to **California State Plane Zone 3** (EPSG:2227). Include the reprojection code in `landsat.py`.

Hint: Use `rasterio.warp.reproject()` or `rasterio.warp.calculate_default_transform()` combined with a write operation. The rasterio docs at [rasterio.readthedocs.io/en/latest/topics/reproject.html](https://rasterio.readthedocs.io/en/latest/topics/reproject.html) cover this workflow.

---

## Submission

1. Add `README.md` (with your answers), `landsat.py`, `screencap_mndwi.png`, and `screencap_ndvi_difference.png` to a branch named `rasterio`
2. Commit: `Add rasterio assignment — script, screenshots, and answers`
3. Push and open a Pull Request from `rasterio` → `master`
4. Do NOT merge — leave the PR open for instructor review

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `CPLE_HttpResponseError` when reading from AWS | The public Landsat COG bucket occasionally has access issues. Try again later, or use `GDAL_HTTP_UNSAFESSL=YES` environment variable if on a restricted network |
| `rasterio.errors.CRSError` during reprojection | Make sure you are using a valid EPSG code. Look up codes at [epsg.io](https://epsg.io) |
| `ImportError: No module named 'rasterio'` | Install rasterio in the `geo37` conda environment, not the base environment |
| Very slow reads from AWS | Use the `overview_level` parameter in `rasterio.open()` to read a decimated (lower resolution) overview for testing |
