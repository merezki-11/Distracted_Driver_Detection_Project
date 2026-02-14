# Distracted Driver Detection using MobileNetV2

This repository contains a Deep Learning solution to identify distracted driving behaviors using the State Farm Distracted Driver Detection dataset. The project utilizes Transfer Learning and Fine-Tuning to achieve high accuracy in real-world scenarios.

##  Key Features
* **Transfer Learning:** Utilizes the MobileNetV2 architecture for efficient image classification.
* **Data Augmentation:** Implements random flips, rotations, and zooms to improve model robustness.
* **Performance Tracking:** Includes Early Stopping and Fine-Tuning stages to optimize convergence.
* **Evaluation:** Comprehensive visualization using Confusion Matrices and accuracy/loss curves.

##  Dataset Classes
The model classifies 10 specific behaviors:
* **c0:** Safe driving
* **c1:** Texting (right)
* **c2:** Talking on phone (right)
* **c3:** Texting (left)
* **c4:** Talking on phone (left)
* **c5:** Operating radio
* **c6:** Drinking
* **c7:** Reaching behind
* **c8:** Hair / makeup
* **c9:** Talking to passenger

##  Installation & Setup
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/distracted-driver-detection.git](https://github.com/your-username/distracted-driver-detection.git)

2. Install dependencies:

pip install -r requirements.txt

3. Run the script (requires Kaggle API setup for kagglehub).

##  Model Evaluation & Results

### Training Progress

The model was trained in two stages: initial feature extraction followed by fine-tuning the top layers of MobileNetV2.

Below are the accuracy and loss curves for the initial training phase (feature extraction) and the subsequent fine-tuning phase.

| Phase | Accuracy & Loss Plots |
| :--- | :--- |
| **Initial Training** | ![Training Results](Results/training_plots.png) |
| **Fine-Tuning** | ![Fine-Tuning Results](Results/finetune_plots.png) |

### Performance Analysis
The model achieves high precision across most classes, as evidenced by the strong diagonal in the confusion matrix.

### Confusion Matrix
The following matrix illustrates the model's performance across all 10 distraction categories on the test dataset.

<p align="center">
  <img src="Results/confusion_matrix.png" width="600" alt="Confusion Matrix">
</p>
> **Observation:** The matrix shows slight confusion between classes with similar physical movements (e.g., texting vs. talking on the phone with the same hand), which is expected in complex real-world visual data.