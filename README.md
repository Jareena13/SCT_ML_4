# SkillCraft Technology - Task 04

## Hand Gesture Recognition Using SVM

This project implements a Support Vector Machine (SVM) model to recognize and classify different hand gestures from image data.

## Objective

To develop a hand gesture recognition model capable of identifying different hand gestures for intuitive human-computer interaction and gesture-based control systems.

## Dataset

LeapGestRecog Hand Gesture Recognition Database.

A smaller balanced subset was used for faster processing:

- 10 gesture classes
- 100 images per class
- 1,000 images total
- Images from subject 00

## Gesture Classes

- Palm
- L
- Fist
- Fist Moved
- Thumb
- Index
- OK
- Palm Moved
- C
- Down

## Methodology

1. Loaded the hand gesture images.
2. Selected 100 images from each gesture class.
3. Converted images to grayscale.
4. Resized images to 64 × 64 pixels.
5. Flattened images into 4,096 features.
6. Split the dataset into 80% training and 20% testing.
7. Applied StandardScaler for feature scaling.
8. Trained an SVM classifier using an RBF kernel.
9. Generated predictions on the test dataset.
10. Evaluated the model using accuracy, classification report, and confusion matrix.

## Model

- Algorithm: Support Vector Machine (SVM)
- Kernel: RBF
- C: 10
- Gamma: scale

## Results

**Test Accuracy: 100.00%**

- Training samples: 800
- Testing samples: 200
- Training time: 0.90 seconds

All 10 gesture classes achieved:

- Precision: 1.00
- Recall: 1.00
- F1-score: 1.00

## Visualizations

The project includes:

- Confusion matrix
- Sample gesture predictions

## Technologies Used

- Python
- Google Colab
- NumPy
- OpenCV
- Matplotlib
- Scikit-learn

## Internship

This project was completed as part of the **SkillCraft Technology Internship – Task 04**.
