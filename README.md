# Vision Dataset Quality Checker 🔍

## Overview
This project focuses on evaluating the quality of image datasets and annotations using Deepchecks. It helps identify issues such as:
- Missed annotations
- False annotations
- Label inconsistencies
- Data imbalance

This is especially useful in Computer Vision pipelines where data quality directly impacts model performance.

---

## Problem Statement
While training object detection models, poor annotation quality leads to:
- High false positives
- Missed detections
- Reduced model accuracy

Manual checking is not scalable — hence this automated pipeline.

---

## Solution
Built a validation pipeline using Deepchecks Vision module to:
- Analyze dataset integrity
- Compare ground truth vs expected patterns
- Identify annotation errors at scale

---

## Tech Stack
- Python
- PyTorch
- OpenCV
- Deepchecks (Vision)
- NumPy

---

## Key Features
✔ Detects missed annotations  
✔ Flags false bounding boxes  
✔ Provides dataset insights  
✔ Scalable for large datasets  

---

## Project Structure
