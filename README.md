# Shape vs Texture Bias in Convolutional Neural Networks

## Overview
This project investigates a fundamental question in deep learning:

**Do convolutional neural networks (CNNs) rely more on local texture patterns or on global shape information for image recognition?**

Understanding this inductive bias is important for robustness, generalization, and reliability of vision models.

---

## Experiment Design
The experiment follows a controlled setup:

1. A standard CNN is trained on the CIFAR-10 dataset using normal images.
2. During evaluation, test images are modified by locally shuffling pixels within small patches.
3. This operation destroys **texture information** while approximately preserving **global object shape**.
4. The trained model is evaluated on both normal and texture-shuffled images.

The model architecture and training procedure remain unchanged; only the input representation is altered.

---

## Key Results
- The CNN achieves good accuracy on normal CIFAR-10 images.
- When evaluated on texture-shuffled images, accuracy drops sharply.
- This significant degradation indicates a strong **texture bias** in standard CNNs.

---

## Interpretation
The results suggest that high classification accuracy does not necessarily imply human-like visual understanding.  
CNNs often rely on texture-based shortcuts rather than global shape cues, which helps explain their vulnerability to domain shifts and stylized inputs.

---

## Relevance
This project relates to research on:
- inductive bias in neural n
