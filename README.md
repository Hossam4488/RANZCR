# Interpretable Prediction of Misplaced Catheter Lines in X-ray Radiographs

This project focuses on detecting and classifying **misplaced catheter lines** in chest X-ray images using deep learning while maintaining **model interpretability**. The pipeline integrates advanced preprocessing, segmentation-based localization, and classification using EfficientNet.

---

## Overview
Misplaced catheter lines can lead to serious clinical complications. This work proposes an interpretable deep learning framework that:
- Enhances radiographs through advanced image preprocessing
- Generates segmentation masks for partially labeled data
- Uses hybrid loss functions for robust training
- Achieves high diagnostic performance

---

## Preprocessing
- Applied **Ben Graham’s preprocessing method** to RANZCR X-ray images
- Improved contrast and normalized intensity distribution
- Enhanced visibility of catheter structures

---

## Segmentation for Interpretability
- Used **PAN (Pyramid Attention Network)** to train a segmentation model
- Generated **masks for images without annotations**
- Enabled localization of catheter lines
- Improved model interpretability and clinical relevance

---

## Loss Function
Implemented a **hybrid weighted loss**:
- Softmax Loss
- Cross Entropy Loss

This combination:
- Stabilizes training
- Handles class imbalance
- Improves classification accuracy

---

## Classification Model
- Backbone: **EfficientNet**
- Task: Predict misplaced catheter lines
- Utilized segmentation-guided inputs for improved performance

---

## Dataset
- **RANZCR CLiP Dataset** (Chest Line Position)
- Chest X-ray radiographs with catheter placement labels
- Partial segmentation labels supplemented using PAN-generated masks

---

## Results

| Metric | Score |
|--------|-------|
| ROC-AUC | **96%** |
| Model | EfficientNet |
| Task | Misplaced catheter detection |

---

## Key Features
- ✅ Ben Graham preprocessing  
- ✅ PAN segmentation for mask generation  
- ✅ Weakly supervised learning  
- ✅ Hybrid weighted loss  
- ✅ EfficientNet classification  
- ✅ Interpretable predictions  
- ✅ High ROC-AUC performance  

---

## Interpretability
- Segmentation masks highlight catheter regions
- Helps clinicians understand model decisions
- Improves trust in automated predictions

---

## Future Work
- Add Grad-CAM visualizations
- Lightweight deployment for hospital PACS systems
- Cross-dataset validation

---

## Author
Hossam Sarhan
