# Semantic Segmentation for Building Detection from Satellite Images

## Overview
This project applies **semantic segmentation** techniques to detect buildings from satellite imagery. The results are organized in a structured manner to ensure clarity and easy navigation.

## Folder Structure

- **Best Results**  
  Contains the outputs with the highest accuracy scores. Includes several Jupyter Notebook (`.ipynb`) files.

- **Optuna Experiments**  
  Results from hyperparameter tuning with Optuna to find optimal **batch size** and **learning rate**.

- **U-Net Loss Function Experiments**  
  Comparisons of different loss functions: **Dice**, **Jaccard**, **Binary Cross-Entropy (BCE)**, and **Focal Loss**.

- **U-Net Optimizer Experiments**  
  Experiments with optimizers: **SGD**, **Adam**, and **AdamW**.

- **U-Net ResNet101 Manual Parameter Experiments**  
  Manual trials with different values of **batch size**, **learning rate**, and **image size**.

## Dataset
The project uses the **Massachusetts Buildings Dataset**.  
Incomplete and faulty samples were cleaned to improve usability.  

🔗 [Download the preprocessed dataset here](https://drive.google.com/file/d/1ZpBlZFUhLUv9uCo-maXYQIawYjKxJAyo/view?usp=sharing)

---

## Author
**Ertuğrul Sert**