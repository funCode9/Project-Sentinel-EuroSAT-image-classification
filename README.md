# Project Sentinel: EuroSAT Image Classification 

**Automated Land-Use Classification using Satellite Imagery (EuroSAT)**

##  Executive Summary
As part of **Project Sentinel**, this repository contains the vision engineering pipeline designed to automate the tagging of land-cover patches along a newly developed wildlife reserve-highway corridor. Utilizing the EuroSAT dataset (Sentinel-2 satellite imagery), we developed and evaluated image classifiers capable of running on a satellite pipeline to accurately categorize land patches into 10 distinct classes (e.g., Forest, Highway, River, Residential).

##  Live Implementation
* **Google Colab Notebook:** (https://colab.research.google.com/drive/114U9RnsIp4uCKGUPtm_MzyquwlIXsDwL)

---

##  Model Architectures & Methodology

To determine the most efficient and accurate system for the satellite feed, two distinct approaches were evaluated:

1. **Custom CNN Architecture (Built from Scratch):**
   * A lightweight Convolutional Neural Network designed specifically for this task. It features sequential Convolutional blocks, ReLU activations, and Max Pooling, followed by fully connected layers. 
   * *Purpose:* To test a low-overhead model built purely on the reserve's specific data distribution.

2. **Transfer Learning (Pre-trained Model):**
   * A pre-trained architecture (ResNet/EfficientNet) initialized with ImageNet weights. The final classification head was retrofitted to output the 10 specific EuroSAT classes.
   * *Purpose:* To evaluate the performance of an "off-the-shelf" sensor retrofitted for this specific environmental task.

### Data Augmentation Strategy
To ensure the models generalize well to varying satellite conditions, we tested both models on raw data and augmented data. The augmentation pipeline included:
* Horizontal and Vertical Flips
* Random Rotations
* Image Normalization

---

##  Field Report: Performance Comparison

The models were evaluated based on their validation accuracy and loss curves. Below is the final performance comparison across all four training configurations:

| Model Setup | Augmentation Applied | Final Accuracy |
| :--- | :--- | :--- |
| **Custom CNN (Scratch)** | No | **84.41%** |
| **Custom CNN (Scratch)** | Yes | **87.26%** |
| **Pre-trained CNN (Fine-tuned)** | No | **92.89%** |
| **Pre-trained CNN (Fine-tuned)** | Yes | **89.85%** |

###  Key Takeaways
* **Augmentation Impact:** Applying data augmentation significantly reduced overfitting on the Custom CNN, allowing it to generalize better to unseen satellite patches. 
* **Transfer Learning Dominance:** The pre-trained model vastly outperformed the custom architecture, proving that leveraging pre-learned feature extraction (edges, textures) from ImageNet is highly effective for satellite topography. 
* **Recommendation:** The fine-tuned pre-trained model with data augmentation is the recommended deployment for the Project Sentinel satellite pipeline.

---

##  Confusion Matrix Analysis

Below is the confusion matrix for our best-performing model, demonstrating its ability to distinguish between visually similar classes (e.g., Highway vs. River, or Forest vs. Permanent Crop).

<img width="689" height="702" alt="image" src="https://github.com/user-attachments/assets/4418e7c5-73d6-4aba-9b4b-1c10370fd292" />
