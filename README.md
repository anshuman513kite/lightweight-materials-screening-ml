# lightweight-materials-screening-ml

ML-based exploration of lightweight materials and property trade-offs 
using structural features and machine learning.

## Objective
Build a regression model to predict bulk modulus (log10(K_VRH)) from material 
structure, with a focus on identifying lightweight yet mechanically strong materials.

## Dataset
- Source: Matminer (matbench_log_kvrh)
- Input: Crystal structure
- Target: log10(K_VRH) (bulk modulus)

## Approach
- Feature engineering using matminer (DensityFeatures)
- Model: Random Forest Regressor
- Evaluation: Mean Absolute Error (MAE)

## Results
Model predicts bulk modulus using structural features with good agreement (MAE ~0.12).

## Status
## Summary
This project demonstrates a simple ML pipeline for screening materials based on 
structural features.
