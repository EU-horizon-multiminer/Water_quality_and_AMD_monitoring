# Drone MSI and HSI
## Sequoia: Multispectral Data Loader

The file `Sequoia_data_loader.ipynb` serves as a loader code to import and open the multispectral files collected using the Parrot Sequoia multispectral camera.

The camera captures data across 4 spectral bands: Green, Red, RedEdge, and NIR.

All preprocessing of the data was done using Agisoft Metashape Professional. The preprocessing steps include:

- Building the sparse cloud
- Building the dense cloud
- Generating the mesh
- Creating the DEM (Digital Elevation Model)
- Producing the multispectral orthophotomosaic

The script performs the following tasks:

1.	**Image Loading**: Opens a specified multispectral TIFF image and retrieves its dimensions and spectral bands.
2.	**Band Selection**: Selects a specific spectral band for visualization, normalizes the data to the range [0, 1], and visualizes it using Matplotlib.
3.	**RGB Composite Creatio**n: Extracts and normalizes the blue, green, and red bands to create an RGB composite image, which is also visualized.

Dependencies:
•	GDAL
•	NumPy
•	Matplotlib

Usage: Adjust the tif_path variable to point to your multispectral image file and run the script to visualize individual bands and RGB composites.

## PikaL: Hyperspectral Data Loader

The file `PikaL_data_loader.ipynb` serves as a loader code to import and open the hyperspectral mosaic collected using the Resonon PikaL hyperspectral camera.

The PikaL camera captures data across 150 spectral bands within the spectral range of 380 - 1025 nm.

All preprocessing steps were performed in SpectrononPro, a software developed by the camera's manufacturer. The preprocessing steps include:

- Georectification
- Mosaic building
- Radiance to reflectance transformation

The script includes the following functionalities:

1.	**File Verification**: Checks the existence of the necessary .bip and .hdr files before proceeding.
2.	**Data Loading**: Utilizes the .hdr file to load hyperspectral data and retrieves its dimensions and number of spectral bands.
3.	**Band Visualization**: Selects and visualizes a specific spectral band, displaying it in grayscale using Matplotlib.
4.	**RGB Composite Creation**: Extracts three specified bands to create an RGB composite image, normalizes the pixel values, and visualizes the result.
   
Dependencies:

•	spectral
•	NumPy
•	Matplotlib

Usage: Modify the bip_path and hdr_path variables to point to your hyperspectral data files. Run the script to visualize individual spectral bands and the RGB composite.

## STS-VNIR Spectrometer Preprocessing scripts

### STS-VNIR-Spectrometer: Raw Files Editing for Preprocessing

The `1_OceanOptics_priprava_txt.ipynb` automates the process of editing multiple text files directly downloaded from the STS-Spectrometer within a specified directory. The key features of the script include:

1.	**Directory Traversal**: Searches a designated folder for all .txt files directly downloaded from the STS-VNIR Spectrometer.
2.	**File Modification**: Deletes the last two lines from each text file.
3.	**File Handling**: Opens each file in read/write mode, modifies the content, and saves the changes.

Dependencies: This script relies on the built-in os library.

Usage: Set the folder variable to the path of the directory containing your text files. Run the script to edit all .txt files by removing the specified lines.

### STS-VNIR-Spectrometer: Processing and Visualization

The `2_OceanOptics_reflectance4.ipynb` processes and visualizes spectral data from text files. It performs several key operations:

1.	**Data Loading**: Reads reference and dark current files, as well as multiple sample data files from a specified folder.
2.	**Normalization**: For each sample data file, it normalizes the spectral values using the reference and dark current data, saving the results in a new folder.
3.	**Savitzky-Golay Filtering**: Applies a Savitzky-Golay filter to smooth the normalized spectral data.
4.	**Results Storage**: Saves the filtered data in a separate "SGF" folder for further analysis.
5.	**Visualization**: Plots the smoothed spectral data for all samples in a single figure, enabling comparison across different datasets.

Dependencies:

•	NumPy
•	Matplotlib
•	SciPy

Usage: Set the sample_data_folder, reference_file, and dark_file variables to the appropriate paths. Run the script to process the spectral data and visualize the results.

### STS-VNIR-Spectrometer: Spectral Data Analysis

The `3_OceanOptics_filter.ipynb` analyzes spectral data from text files, calculates NDVI (Normalized Difference Vegetation Index), and generates visualizations. Key functionalities include:

1.	**Data Loading**: Reads spectral data files from a specified folder, including results from a Savitzky-Golay filter.
2.	**NDVI Calculation**: For each file, it calculates the NDVI using reflectance values at specific wavelengths. Files with NDVI values greater than a threshold (0.2) are moved to a designated folder.
3.	**Data Visualization**: Plots the reflectance spectra of all files, displaying the mean and standard deviation across datasets.
o	**Saves plots** of mean curves and standard deviations as images.
4.	**File Management**: Organizes output files into separate directories for NDVI calculations, mean curves, and standard deviations.

Dependencies:

•	NumPy
•	Matplotlib
•	SciPy
•	Pandas

Usage: Set the folder_path variable to the path containing your spectral data files. Run the script to perform analysis and visualize results.

# Satelite MSI
## PlanetScope: Multispectral Data Loader

The file `PlanetScope_data_loader.ipynb` serves as a loader code to import and open multispectral files collected using PlanetScope satellites.

The data captures information across 8 spectral bands.

All preprocessing of the data was done using Agisoft Metashape Professional. The preprocessing steps include:

- Building the sparse cloud
- Building the dense cloud
- Generating the mesh
- Creating the DEM (Digital Elevation Model)
- Producing the multispectral orthophotomosaic

The script performs the following tasks:

1. **Image Loading**: Opens a specified multispectral TIFF image and retrieves its dimensions and spectral bands.
2. **Band Selection**: Selects a specific spectral band for visualization, normalizes the data to the range [0, 1], and visualizes it using Matplotlib.
3. **RGB Composite Creation**: Extracts and normalizes the blue, green, and red bands to create an RGB composite image, which is also visualized.

Dependencies:

- GDAL
- NumPy
- Matplotlib

Usage: Adjust the `tif_path` variable to point to your multispectral image file and run the script to visualize individual bands and RGB composites.


