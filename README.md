# Multispectral Data Loader

The file "Sequoia_data_loader.ipynb" serves as a loader code to import and open the multispectral files collected using the Parrot Sequoia multispectral camera.

The camera captures data across 4 spectral bands: Green, Red, RedEdge, and NIR.

All preprocessing of the data was done using Agisoft Metashape Professional. The preprocessing steps include:

- Building the sparse cloud
- Building the dense cloud
- Generating the mesh
- Creating the DEM (Digital Elevation Model)
- Producing the multispectral orthophotomosaic
