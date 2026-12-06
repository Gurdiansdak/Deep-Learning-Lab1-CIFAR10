# Deep Learning – Lab Assignment 1

## CNN Image Classification on CIFAR-10

### Objective
Develop and evaluate a Convolutional Neural Network (CNN) for image classification using the CIFAR-10 dataset.

### Dataset
- Training images: 50,000
- Testing images: 10,000
- Image size: 32 × 32 pixels
- Number of classes: 10
- Pixel normalization applied

### Technologies
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab

### Model Architecture
- Convolutional layers
- ReLU activation
- Max pooling layers
- Fully connected layers
- Softmax output layer
- Total parameters: 356,810

### Training Results
| Metric | Result |
|---|---:|
| Epochs | 10 |
| Training Accuracy | 81.51% |
| Validation Accuracy | 72.45% |
| Test Accuracy | 72.19% |
| Test Loss | 0.9508 |
| Macro F1-score | 0.72 |
| Training Time | 18.42 minutes |

### Batch Size Experiment
| Batch Size | Test Accuracy | Training Time |
|---|---:|---:|
| 2 | 48.95% | 272.84 s |
| 32 | 54.05% | 100.39 s |

The batch size experiment used a smaller dataset subset.

### Repository Contents
- `Lab_01_CNN_CIFAR10 (1).ipynb` – Complete notebook with implementation, training and evaluation.
- `Lab_01_CNN_CIFAR10_Model.zip` – Saved trained model archive.

### How to Run
1. Download the Jupyter notebook.
2. Open it in Google Colab.
3. Run all cells in order.
4. Review the evaluation metrics and visualizations.

### Conclusion
The CNN achieved 72.19% test accuracy on CIFAR-10. The experiment demonstrated the effectiveness of convolutional neural networks for image classification. Further improvements could include data augmentation, architecture optimization and additional training.

### Dataset Source
https://www.cs.toronto.edu/~kriz/cifar.html
