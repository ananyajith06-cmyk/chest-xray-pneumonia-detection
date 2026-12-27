# Chest X-ray Pneumonia Detection

A beginner project that classifies chest X-rays as normal or pneumonia,
using EfficientNetB0 transfer learning in TensorFlow (Google Colab).

## Method
- Images resized to 224 x 224
- 15% of the training set used for validation
- Class weights to handle class imbalance
- Transfer learning, then fine-tuning
- Grad-CAM to see which regions influenced predictions

## Results (624 test images)
- Accuracy: 89%
- Pneumonia sensitivity: 92%
- Specificity: 84%

## Limitations
- Tested on one dataset only
- Grad-CAM shows some attention outside the lungs
- Fine-tuning gave lower validation accuracy than the frozen model
- Not for medical diagnosis

## Dataset
Chest X-Ray Images (Pneumonia), Paul Mooney, Kaggle

Built with help from an AI assistant.
