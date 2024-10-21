# Multispectral Data Loader

The file "Sequoia_data_loader.ipynb" serves as a loader code to import and open the multispectral files collected using the Parrot Sequoia multispectral camera.

The camera captures data across 4 spectral bands: Green, Red, RedEdge, and NIR.

All preprocessing of the data was done using Agisoft Metashape Professional. The preprocessing steps include:

- Building the sparse cloud
- Building the dense cloud
- Generating the mesh
- Creating the DEM (Digital Elevation Model)
- Producing the multispectral orthophotomosaic

This Python script utilizes the GDAL library to process and visualize multispectral images captured by the Sequoia sensor. The script performs the following tasks:

1.	Image Loading: Opens a specified multispectral TIFF image and retrieves its dimensions and spectral bands.
2.	Band Selection: Selects a specific spectral band for visualization, normalizes the data to the range [0, 1], and visualizes it using Matplotlib.
3.	RGB Composite Creation: Extracts and normalizes the blue, green, and red bands to create an RGB composite image, which is also visualized.

Dependencies:
•	GDAL
•	NumPy
•	Matplotlib

Usage: Adjust the tif_path variable to point to your multispectral image file and run the script to visualize individual bands and RGB composites.
