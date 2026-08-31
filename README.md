# Tomato Leaf Disease Classification using SqueezeNet and SE Attention

This project focuses on multi-class classification of tomato leaf diseases using deep learning and image processing. The main aim was to build a lightweight model and check whether channel attention can improve the classification of visually similar and minority disease classes.

## Project Overview

A baseline SqueezeNet1.1 model was first implemented for tomato leaf disease classification. A second model was then developed by adding a Squeeze-and-Excitation (SE) attention block after the SqueezeNet feature extractor.

The baseline model achieved 90.24% test accuracy, while the proposed SqueezeNet1.1 + SE model achieved 95.44% test accuracy.

## Dataset

The project uses a tomato leaf multi-class image classification dataset with 8 classes.

The classes are:

1. Early Blight
2. Healthy
3. Late Blight
4. Leaf Miner
5. Magnesium Deficiency
6. Nitrogen Deficiency
7. Potassium Deficiency
8. Spotted Wilt Virus

The test set contains 461 samples.

The images were resized and normalized before training. Training images were augmented using random resized cropping, horizontal and vertical flipping, rotation and color jitter.

## Method

The complete workflow was implemented using Python and PyTorch.

The main steps were:

1. Image preprocessing and augmentation.
2. SqueezeNet1.1 used as the baseline feature extractor.
3. Extraction of high-level feature maps from the SqueezeNet Fire modules.
4. Addition of an SE attention block to the proposed model.
5. Channel-wise feature recalibration using global average pooling and fully connected layers.
6. Classification of the eight disease classes using a lightweight classifier head.
7. Comparison of the baseline and proposed models using accuracy, precision, recall and F1-score.

## Baseline Model

The baseline uses SqueezeNet1.1 as the feature extractor.

SqueezeNet was selected because it provides a relatively lightweight convolutional architecture while still learning useful visual features from images.

The final feature representation is passed through a classifier head to predict the eight disease classes.

**Test Accuracy: 90.24%**

## Proposed Model

The proposed model adds a Squeeze-and-Excitation (SE) attention block to the SqueezeNet1.1 feature extractor.

The SE block first applies global average pooling to the feature maps. The resulting channel information is passed through two fully connected layers with ReLU and Sigmoid activation. The resulting weights are used to rescale the feature channels.

This allows the network to give more importance to useful channels and reduce the contribution of less useful ones.

**Test Accuracy: 95.44%**

**Improvement over baseline: +5.20 percentage points**

## Results

| Model | Test Accuracy | Macro F1 |
|---|---:|---:|
| SqueezeNet1.1 | 90.24% | 0.90 |
| SqueezeNet1.1 + SE | 95.44% | 0.95 |

The proposed model also improved the F1-score for several classes.

| Class | Baseline F1 | Proposed F1 |
|---|---:|---:|
| Early Blight | 0.91 | 0.98 |
| Healthy | 0.85 | 1.00 |
| Late Blight | 0.86 | 0.96 |
| Leaf Miner | 0.93 | 0.94 |
| Magnesium Deficiency | 0.97 | 0.99 |
| Nitrogen Deficiency | 0.95 | 0.95 |
| Potassium Deficiency | 0.93 | 0.93 |
| Spotted Wilt Virus | 0.80 | 0.92 |

The largest F1-score improvement was observed for Spotted Wilt Virus, increasing from 0.80 to 0.92.

## Why SE Attention

A normal convolutional network learns many feature channels, but all channels are not equally useful for every image.

The SE block was added to make the model learn the importance of each channel. This is useful in tomato leaf images because different diseases can have similar visual patterns, while some disease characteristics may appear only in specific regions or feature channels.

The results show that adding channel attention improved the overall classification performance compared with the baseline SqueezeNet model.

## Project Contribution

The main contribution of this project was the modification of a lightweight SqueezeNet1.1 architecture with an SE attention mechanism and its evaluation against the original baseline.

The project also involved studying the complete image classification workflow, including image preprocessing, augmentation, CNN feature extraction, attention mechanisms, model training and class-wise evaluation.

## Key Learning

This project provided practical experience in applying deep learning to image classification problems. It helped in understanding how convolutional feature extraction works, how attention can improve feature selection, and how class-wise precision, recall and F1-score can reveal improvements that are not visible from accuracy alone.

## Technologies

Python, PyTorch, Torchvision, NumPy, Pandas, Matplotlib, Deep Learning, CNN, SqueezeNet, Squeeze-and-Excitation Attention, Image Classification, Image Augmentation
