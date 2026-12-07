# INFO6147
Deep learning with PyTorch

# Satellite Image Restoration Using a Convolutional Denoising Autoencoder

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![GIS](https://img.shields.io/badge/GIS-Spatial%20Analysis-green)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

## Project Overview

This project investigates the application of deep learning
in Geographic Information Systems (GIS) and remote sensing
through satellite image restoration.

A convolutional denoising autoencoder was developed using
PyTorch to remove simulated Gaussian noise from Sentinel-2
satellite imagery obtained from the EuroSAT dataset.

The project also examines how reconstruction performance
varies across different land cover categories and geographic
locations.

## Project Objectives

- Develop a convolutional denoising autoencoder for satellite
  image restoration.
- Evaluate the effectiveness of the model in removing
  simulated Gaussian noise.
- Compare reconstruction performance across ten land cover
  categories.
- Investigate the spatial distribution of reconstruction
  performance using geographic metadata.
- Explore potential applications of deep learning in GIS
  and remote sensing.

## Dataset

The EuroSAT dataset contains 27,000 satellite images derived
from Sentinel-2 imagery.

| Attribute | Description |
|---|---|
| Total available images | 27,000 |
| Selected images | 10,000 |
| Image dimensions | 64 x 64 pixels |
| Colour channels | RGB |
| Land cover categories | 10 |
| Geographic coverage | Europe |

A balanced subset of 10,000 images was selected, consisting
of 1,000 images from each land cover category.

### Land Cover Distribution

![Land Cover Distribution](images/land_cover_distribution.png)

### Dataset Splitting

| Dataset | Images | Percentage |
|---|---:|---:|
| Training | 7,000 | 70% |
| Validation | 1,500 | 15% |
| Testing | 1,500 | 15% |

## Methodology

### Data Preprocessing

- Converted satellite images into PyTorch tensors.
- Scaled pixel values to a range of 0 to 1.
- Introduced simulated Gaussian noise using a noise factor
  of 0.2.
- Clipped corrupted pixel values to remain between 0 and 1.
- Used original images as reconstruction targets.

### Model Architecture

A convolutional denoising autoencoder consisting of three
convolutional encoder layers and three transposed
convolutional decoder layers was developed.

| Layer | Output Dimensions |
|---|---|
| Input | 3 x 64 x 64 |
| Encoder Conv2d 1 | 16 x 32 x 32 |
| Encoder Conv2d 2 | 32 x 16 x 16 |
| Encoder Conv2d 3 | 64 x 8 x 8 |
| Decoder ConvTranspose2d 1 | 32 x 16 x 16 |
| Decoder ConvTranspose2d 2 | 16 x 32 x 32 |
| Output | 3 x 64 x 64 |

ReLU activation functions were used in the hidden layers,
while a Sigmoid activation function was applied to the
output layer to maintain valid normalized pixel values.

### Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Environment | Google Colab |
| Hardware | GPU (CUDA) |
| Epochs | 30 |
| Batch size | 64 |
| Learning rate | 0.001 |
| Optimizer | Adam |
| Loss function | Mean Squared Error |
| Noise factor | 0.2 |
| Training time | 129.43 seconds |

## Training and Validation

The model demonstrated decreasing training and validation
loss throughout the training process, with no clear evidence
of significant overfitting.

| Metric | Final Value |
|---|---:|
| Training loss | 0.0020 |
| Validation loss | 0.0021 |

![Model Convergence](images/convergence.png)

## Model Evaluation

The model was evaluated using three image reconstruction
metrics:

- Mean Squared Error (MSE)
- Peak Signal-to-Noise Ratio (PSNR)
- Structural Similarity Index Measure (SSIM)

### Overall Results

| Metric | Noisy Images | Reconstructed Images |
|---|---:|---:|
| MSE | 0.0354 | 0.0020 |
| PSNR | 14.5164 dB | 28.4956 dB |
| SSIM | 0.1257 | 0.7274 |

The autoencoder achieved:

- 94.23% reduction in MSE.
- 13.98 dB improvement in PSNR.
- 0.6016 improvement in SSIM.

### Image Reconstruction

![Satellite Image Reconstruction](images/reconstruction.png)

The reconstructed images demonstrate substantial noise
reduction, although some fine spatial details and geographic
boundaries were lost during reconstruction.

### Reconstruction Performance by Land Cover

![SSIM by Land Cover](images/ssim_land_cover.png)

Forest and SeaLake achieved the highest structural similarity
scores of 0.8520 and 0.8503, respectively.

Residential imagery achieved the lowest SSIM score of 0.5335,
potentially due to its complex spatial characteristics.

## Spatial Analysis

Geographic metadata was integrated with the reconstruction
evaluation results through an attribute join using unique
image identifiers.

| Spatial Attribute | Value |
|---|---:|
| Total test images | 1,500 |
| Geographically matched images | 567 |
| Unmatched images | 933 |
| Geographic coverage | 37.80% |

Polygon centroids were calculated using EPSG:3035 and
transformed to EPSG:4326 for interactive mapping.

Folium and Esri World Imagery were used to visualize the
geographic distribution of reconstructed SSIM scores.

![Spatial Analysis](images/spatial_analysis.png)

### Interactive Map

[Download the interactive spatial analysis map](spatial_data/EuroSAT_SSIM_Spatial_Analysis.html)

[Download the GeoPackage](spatial_data/EuroSAT_Spatial_Analysis.gpkg)

The interactive map allows users to explore individual image
locations and their associated reconstruction metrics.
An internet connection is required to load the basemap.

## GIS and Remote Sensing Applications

Potential applications include:

- Satellite image preprocessing
- Environmental monitoring
- Agricultural monitoring
- Hydrological analysis
- Land use and land cover mapping
- Urban spatial analysis

## Limitations

- Gaussian noise was artificially generated.
- Reconstructed images experienced some loss of spatial detail.
- Only RGB spectral bands were considered.
- Images were limited to 64 x 64 pixels.
- Geographic metadata was available for only 37.80% of test
  images.
- Random dataset splitting does not guarantee geographic
  independence.
- Downstream GIS performance was not evaluated.

## Future Improvements

- Implement a U-Net architecture with skip connections.
- Evaluate additional noise types and intensities.
- Incorporate multispectral satellite imagery.
- Investigate alternative reconstruction loss functions.
- Conduct spatial autocorrelation analysis.
- Evaluate the impact of denoising on downstream GIS tasks.

## Technologies Used

- Python
- PyTorch
- TorchVision
- NumPy
- Pandas
- Matplotlib
- Scikit-image
- GeoPandas
- Folium
- Google Colab
- Esri World Imagery

## Installation and Usage

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the EuroSAT autoencoder notebook and execute the cells
sequentially.

Alternatively, open the notebook using Google Colab and
enable GPU acceleration.

The EuroSAT dataset and geographic metadata are downloaded
within the notebook.

## Repository Structure

```text
.
├── EuroSAT_autoencoder.ipynb
├── README.md
├── requirements.txt
├──EuroSAT_SSIM_Spatial_Analysis.html
├── .gitignore
├── images/
│   ├── land_cover_distribution.png
│   ├── convergence.png
│   ├── reconstruction.png
│   ├── ssim_land_cover.png
│   └── spatial_analysis.png
├── report/
│   └── INFO-6147_Capstone_Report.pdf
```

## References and Data Sources

### Dataset
- [EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification — Helber et al. (2019)](https://doi.org/10.1109/JSTARS.2019.2918242)

### Image Quality Evaluation
- [What is PSNR? Formula, Good dB Values & Python Code — Sapunov (2026)](https://www.forasoft.com/learn/video-quality/articles-vqm/psnr-explained)
- [SSIM Explained: Structural Similarity vs PSNR Quality — Sapunov (2026)](https://www.forasoft.com/learn/video-quality/articles-vqm/ssim-explained)

### Geographic Metadata
- [GeoParquet Catalog of STAC Items for the EuroSAT Dataset](https://zenodo.org/records/15209589)
- [EuroSAT Dataset](https://github.com/phelber/eurosat)
- [EuroSAT TorchVision Documentation](https://docs.pytorch.org/vision/stable/generated/torchvision.datasets.EuroSAT.html)
- [EuroSAT Geographic Metadata](https://zenodo.org/records/15209589)
- [Stacked Denoising Autoencoders - Vincent et al. (2010)](https://jmlr.org/papers/v11/vincent10a.html)

## Acknowledgements

This project was developed as part of the Artificial
Intelligence and Machine Learning graduate certificate
program at Fanshawe College.

The project combines deep learning techniques with GIS
and remote sensing concepts to investigate satellite image
restoration.
