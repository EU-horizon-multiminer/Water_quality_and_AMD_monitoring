# Sequoia: Multispectral Data Loader

The file `Sequoia_data_loader.ipynb` serves as a loader code to import and open the multispectral files collected using the Parrot Sequoia multispectral camera.

The camera captures data across 4 spectral bands: Green, Red, RedEdge, and NIR.

All preprocessing of the data was done using Agisoft Metashape Professional. The preprocessing steps include:

- Building the sparse cloud
- Building the dense cloud
- Generating the mesh
- Creating the DEM (Digital Elevation Model)
- Producing the multispectral orthophotomosaic

The script performs the following tasks:

1.	Image Loading: Opens a specified multispectral TIFF image and retrieves its dimensions and spectral bands.
2.	Band Selection: Selects a specific spectral band for visualization, normalizes the data to the range [0, 1], and visualizes it using Matplotlib.
3.	RGB Composite Creation: Extracts and normalizes the blue, green, and red bands to create an RGB composite image, which is also visualized.

Dependencies:
•	GDAL
•	NumPy
•	Matplotlib

Usage: Adjust the tif_path variable to point to your multispectral image file and run the script to visualize individual bands and RGB composites.

# PikaL Hyperspectral Data Loader

The file `PikaL_data_loader.ipynb` serves as a loader code to import and open the hyperspectral mosaic collected using the Resonon PikaL hyperspectral camera.

The PikaL camera captures data across 150 spectral bands within the spectral range of 380 - 1025 nm.

All preprocessing steps were performed in SpectrononPro, a software developed by the camera's manufacturer. The preprocessing steps include:

- Georectification
- Mosaic building
- Radiance to reflectance transformation

The script includes the following functionalities:

1.	File Verification: Checks the existence of the necessary .bip and .hdr files before proceeding.
2.	Data Loading: Utilizes the .hdr file to load hyperspectral data and retrieves its dimensions and number of spectral bands.
3.	Band Visualization: Selects and visualizes a specific spectral band, displaying it in grayscale using Matplotlib.
4.	RGB Composite Creation: Extracts three specified bands to create an RGB composite image, normalizes the pixel values, and visualizes the result.
   
Dependencies:

•	spectral
•	NumPy
•	Matplotlib

Usage: Modify the bip_path and hdr_path variables to point to your hyperspectral data files. Run the script to visualize individual spectral bands and the RGB composite.


