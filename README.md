High-Resolution (0.05°) Global Surface Soil Moisture Dataset Generation¶
This repository contains the source code and processing scripts for generating and validating the 0.05° resolution global surface soil moisture (SM) dataset.

The code provided here supports the Data Descriptor manuscript submitted to Scientific Data, detailing the methodology from raw data preprocessing to machine learning-based generation and rigorous technical validation across different aridity conditions and vegetation densities.

📁 Repository Structure
1_preprocessing/: Scripts for data cleaning, coordinate alignment, spatial resampling, and interpolation methods.
2_model_training/: Implementation of the XGBoost machine learning algorithm for SM downscaling and prediction.
3_postprocessing/: Scripts for cumulative distribution function (CDF) matching to correct biases.
4_validation/: Code for computing quantitative metrics (R, RMSE, Bias, ubRMSE) against in situ observations.
environment.yml: Conda environment file listing all necessary dependencies.
🛠️ Installation & Requirements
To reproduce this environment, please install Miniconda and run the following command:

conda env create -f environment.yml
conda activate sm_generation
