# Spectral Data Processor

The GUI application (`SpectralPreprocesser.ipynb`) for bulk processing, cleaning, analyzing, and exporting spectroscopic data. Built with Python, Tkinter, Matplotlib, and SciPy.

**Note on Environment:** This tool features a full desktop GUI. While it is fully compatible with **Jupyter Notebook**, it will open as a separate, standalone desktop window rather than rendering inline within the notebook cells.

## Key Features

* **Tab 1: Preparation & Trimming**
  * Bulk trim spectral `.txt` files to match a specific reference template.
  * Smart line-matching and manual row deletion across entire directories.
* **Tab 2: Savitzky-Golay Filtering (SGF) & Analysis**
  * Automatically calculate reflectance from raw data using reference (White) and dark measurements.
  * Apply and instantly visualize Savitzky-Golay smoothing (adjustable window & polynomial order).
  * Auto-calculate spectral quality metrics: **SNR, RMSE, MAE, Max Deviation, and SAM (Spectral Angle Mapper)**.
* **Tab 3: NDVI & Outlier Filters**
  * Automatically compute NDVI (default settings is using ~775nm and ~675nm bands).
  * Bulk filter spectra based on an NDVI threshold or a standard deviation (STD) multiplier.
  * Compute and save mean and STD of the cleaned spectral set.
* **Tab 4: Stats Viewer & Export**
  * Visualize aggregated mean spectra with shaded standard deviation.
  * **Export to ENVI Spectral Library:** Save selected spectra directly to `.sli` and `.hdr` formats.
  * **Export to Excel:** Save the data to localized `.csv` files for easy reporting.
* **Tab 5: Built-in Documentation**
  * In-app reference for all mathematical formulas and algorithms used by the software.

Dependencies:
• SciPy
• NumPy
• Matplotlib

# User Guide

This guide explains the standard workflow for processing a batch of raw spectral measurements.

Input Data Format:

The application processes spectral data in plain text format (.txt).
Each file should contain two whitespace/tab-separated columns:

Column 1: Wavelength (X-axis, e.g., in nm)
Column 2: Intensity/Count (Y-axis)
Decimals can be either periods (.) or commas (,), the app will handle them automatically.

## 1. Clean Your Data (Tab 1)
If your spectrometer outputs files with different row counts (e.g., extra header lines), use this tab to unify them.
1. Click **Load Template** and select a `.txt` file that has the correct number of rows.
2. Click **Select Folder** and choose the directory containing your raw measurements.
3. Click **Select All**, then click **TRIM BY TEMPLATE**. The app will automatically remove extra lines from all files to match your template.

## 2. Reflectance & Smoothing (Tab 2)
Convert raw intensities into Reflectance and apply smoothing.
1. Click **Load Reference** (White reference) and **Load Dark** (Dark current). The indicators will turn ✅ Green.
2. Click **Measurement Folder** to load your trimmed data.
3. Use the **Radio buttons** (Intensity, Raw, Smooth) to toggle views.
4. Adjust the **Savitzky-Golay sliders** (Window size and Polynomial order) to smooth the data. Watch the live plot update.
5. Check the **Quality (Avg)** panel for overall SNR, RMSE, and SAM.
6. Click **SAVE** to generate a new folder containing the smoothed Reflectance data.

## 3. Filter Outliers (Tab 3)
Remove bad measurements (e.g., shadows, sensor errors) from your smoothed data.
1. Load the folder you just saved in 2.
2. The app will automatically calculate the **NDVI** for each spectrum.
3. **Automatic Filtering:**
   * Enter an NDVI threshold and click **Filter NDVI**, OR
   * Enter an STD multiplier (e.g., 1.5) and click **Filter Outliers**.
4. Click **Move SELECTED** to quarantine the bad files into a separate folder.
5. Click **SAVE AVERAGE** to compute and save the final Mean and STD of the remaining clean data.

## 4. Visualize and Export (Tab 4)
Review your final aggregated data and export it for publication or further GIS analysis.
1. Click **Load Stats Folder** and select the folder where you saved the averages (usually named `stat_final`).
2. Toggle the checkboxes to show/hide specific mean spectra. Check "SHOW STD (BANDS)" to visualize variance.
3. **To Export:**
   * Fill in the metadata (Library Name, Author, Sensor).
   * Click **EXPORT ENVI (.sli/.hdr)** to use the data in software like ENVI, QGIS, or ArcGIS.
   * Click **EXPORT TO EXCEL (.csv)** to save the numerical data for Excel.

## Mathematical Reference
If you ever need to check how a value (like SAM or Reflectance) is calculated, navigate to **Tab 5: Formula Documentation** for a full breakdown directly inside the app.

# PLSR Spectroscopy Analysis Tool

The GUI application (`UniSpectra.ipynb`) for performing Partial Least Squares Regression (PLSR) on spectroscopic data. Built with Python, Tkinter, Scikit-Learn, and Matplotlib.

**Note on Environment:** This tool features a full desktop GUI. While it is designed to be executed from a **Jupyter Notebook**, it will open as a separate, standalone desktop window rather than rendering inline within the notebook cells.

## Key Features

* **GUI**: Easy-to-use pop-up interface for data loading, parameter configuration, and analysis.
* **Excel Integration**: Directly load `.xlsx` files, choose specific sheets, and dynamically select target variables (Y), sample names, and spectral ranges (X).
* **Advanced PLSR Modeling**:
    * Configurable number of Latent Variables (Components).
    * Cross-Validation options: Leave-One-Out (LOO) or K-Fold.
    * Adjustable tolerance and maximum NIPALS iterations.
* **Interactive Chemometric Dashboards**:
    * **Tab 1: Stats & Model Graphs**: Calibration vs. Cross-Validation scatter plots with automated metrics (R², RMSE, Bias, RPD) and interactive sample exclusion (outlier removal).
    * **Tab 4-6: Spectral Analysis**: Interactive X-Loadings, Regression Coefficients, and original spectra visualization with auto-peak detection and Region of Interest (ROI) highlighting.
    * **Tab 7: Component Optimization**: RMSECV vs. Number of Components plot to prevent overfitting.
* **Interactivity**: Hover cursors (`mplcursors`), dynamic zooming, legend editor and an export settings dialog for figure saving.

Dependencies:
• SciPy
• SciKit-Learn
• NumPy
• Pandas
• Matplotlib
• mplcursors
• openpyxl

# Quick Start & User Guide

This guide will walk you through the basic workflow, from loading your data to exporting your results.

Input Data Format:

The application expects an Excel file (.xlsx) structured as a standard data matrix:
Rows: Individual samples/observations.
Columns: * One column for Sample Names/IDs.
One (or more) columns for Reference/Target values (Y).
Multiple columns representing spectral data (X), ideally with numeric headers (e.g., wavelengths in nm like 400, 401, 402...).

## 1. Load Your Data
1. In the first section labeled **"1. Load Data from Excel"**, click the **Select Excel File (.xlsx)** button.
2. Browse your computer and select your prepared dataset. 
3. The selected filename will appear below the button.

## 2. Define Your Variables
Move to the **"2. Select Data Ranges"** section:
1. **Excel Sheet:** Choose the specific sheet containing your data from the dropdown menu.
2. **Target Variable (Y):** Select the column you want to predict (e.g., concentration, moisture).
3. **Sample Name Column:** Select the column that contains unique identifiers for your samples.
4. **Spectra Columns (X):** In the listbox, highlight all the columns representing your spectral wavelengths. (You can click and drag, or use `Shift` / `Ctrl` to select multiple).
5. Click **Confirm Spectra Selection**. The text below will turn green if successful.

## 3. Configure the PLSR Model
In the **"3. PLSR Model Settings"** section, set your initial parameters:
* **Number of Components:** Choose the number of Latent Variables (default is usually a good starting point, you can optimize this later).
* **Cross-Validation:** Check "Active" for Full CV (Leave-One-Out) or specify the number of **CV Folds** (e.g., 5 or 10).
* **Scaling:** Leave "Enabled" unless your data is already pre-processed.
* **Max Iterations & Tolerance:** Default values work for 99% of datasets.

## 4. Run and Analyze
Click the large **Run PLSR Analysis** button. A new window with multiple tabs will open:

* **Tab 1: Stats & Model Graphs:** Review overall performance ($R^2$, RMSE) and see calibration vs. validation plots.
* **Tab 2 & 3:** Check for overfitting (Combined Plot) and prediction bias (Residuals).
* **Tab 4 & 5 (Loadings & Coefficients):** Identify which wavelengths are most important for predicting your Target (Y). Use the spinbox to cycle through components.
* **Tab 6 (Spectra):** Visually inspect your input data. 
* **Tab 7 (Optimization):** Look for the minimum point on the RMSECV curve to find the optimal "Number of Components".

## 5. Refine Your Model (Outlier Removal)
If you spot an outlier in the graphs:
1. Go to **Tab 1**.
2. Look at the **Sample Exclusion Manager** table on the right.
3. Find the problematic sample, click the checkbox `[x]` to uncheck it `[ ]` (it will turn gray).
4. Click the **Update Model / Recalculate** button at the bottom. The model and all graphs will instantly update without the excluded sample.

## 6. Exporting Results
* **Copy Data to Excel:** In Tab 1, click **Copy Statistics to Clipboard**. You can now directly paste the formatted table into Excel.
* **Save High-Quality Graphs:** On any graph tab, click the **Save (Disk icon)** in the toolbar. A dialog will appear allowing you to adjust the export DPI (resolution), font sizes, and line widths with a live preview before saving it as a PNG, PDF, or SVG.

---

## Author

**Martin Kýhos**.
Czech Geological Survey.
Contact: martin.kyhos@geology.cz

## Acknowledgment

The presented code was conducted under the support of the EC grant MultiMiner. The MultiMiner project is funded by the European Union’s Horizon Europe research and innovation actions programme under Grant Agreement No. 10109137474.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
