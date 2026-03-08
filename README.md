# 🖼️ CIFAR-10 Image Classification with Transfer Learning

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-ee4c2c.svg)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

> **Course:** EAI 6010 - Applications of Artificial Intelligence  
> **Institution:** Northeastern University  
> **Author:** John Kingsley Arthur (NUID: 002301967)  
> **Professor:** Ganesh Subramanian

---

## 📋 Project Overview

This project demonstrates **transfer learning** using a pre-trained ResNet18 model for CIFAR-10 image classification, with comprehensive analysis of **overfitting scenarios** and **regularization techniques**.

### 🎯 Key Objectives

- ✅ Implement transfer learning using pre-trained ResNet18
- ✅ Document and visualize overfitting scenarios
- ✅ Compare regularization techniques (Dropout, L2, Data Augmentation)
- ✅ Analyze per-class performance with confusion matrices
- ✅ Implement early stopping for optimal training

---

## 📊 Results Summary

| Metric | Without Regularization | With Regularization |
|--------|:---------------------:|:-------------------:|
| Test Accuracy | ~82% | **~88%** |
| Train-Val Gap | 15%+ ⚠️ | <5% ✅ |
| Optimal Epoch | - | 12-15 |

### Per-Class Performance

| Best Performing | Accuracy | Worst Performing | Accuracy |
|----------------|:--------:|-----------------|:--------:|
| 🚢 Ship | 94% | 🐱 Cat | 78% |
| 🚗 Automobile | 93% | 🐕 Dog | 80% |
| 🚚 Truck | 92% | 🐦 Bird | 83% |

---

## 📁 Project Structure

```
module2/
├── 📓 CIFAR10_Transfer_Learning_Enhanced.ipynb  # Main notebook (embellished)
├── 📓 CIFAR10_Transfer_Learning.ipynb           # Original notebook
├── 📄 Module2_Report.tex                        # LaTeX report (APA format)
├── 📋 requirements.txt                          # Python dependencies
└── 📖 README.md                                 # This file
```

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/jkinarthur/CIFAR10-Transfer-Learning.git
cd CIFAR10-Transfer-Learning
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Notebook
```bash
jupyter notebook CIFAR10_Transfer_Learning_Enhanced.ipynb
```

---

## 🔧 Requirements

```txt
torch>=2.0.0
torchvision>=0.15.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.2.0
tqdm>=4.65.0
```

### GPU Support (Recommended)
```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

---

## 🧪 Experiments

### Experiment 1: Overfitting Demonstration
Training **without regularization** to show overfitting behavior:
- No data augmentation
- No L2 regularization  
- No early stopping
- **Result:** 15%+ train-val accuracy gap

### Experiment 2: Regularized Training
Training **with all regularization techniques**:
- Data augmentation (flip, rotate, jitter)
- L2 regularization (weight_decay=0.01)
- Dropout (50%, 30%)
- Early stopping (patience=5)
- **Result:** <5% gap, 88% test accuracy

### Experiment 3: Pre-trained vs. From Scratch
Comparing transfer learning with random initialization:
- **Pre-trained:** ~88% accuracy
- **From scratch:** ~76% accuracy
- **Improvement:** +12%

---

## 📈 Visualizations

The notebook generates the following visualizations:

| Visualization | Description |
|--------------|-------------|
| `overfitting_demonstration.png` | Loss/accuracy curves showing overfitting |
| `regularized_training.png` | Training with regularization |
| `pretrained_vs_scratch.png` | Transfer learning comparison |
| `confusion_matrix.png` | Per-class prediction analysis |
| `class_accuracy.png` | Sorted class performance |

---

## 🏗️ Model Architecture

```
ResNet18 (Pre-trained on ImageNet)
├── Conv1 + BatchNorm + ReLU + MaxPool
├── Layer1: 2× BasicBlock (64 filters)
├── Layer2: 2× BasicBlock (128 filters)
├── Layer3: 2× BasicBlock (256 filters)
├── Layer4: 2× BasicBlock (512 filters)
├── AdaptiveAvgPool2d → 512 features
└── Custom Classifier:
    ├── Dropout(0.5)
    ├── Linear(512 → 256) + ReLU
    ├── Dropout(0.3)
    └── Linear(256 → 10)
```

---

## 📚 References

1. He, K., et al. (2016). Deep Residual Learning for Image Recognition. CVPR.
2. Krizhevsky, A. (2009). Learning Multiple Layers of Features from Tiny Images.
3. Srivastava, N., et al. (2014). Dropout: A Simple Way to Prevent Overfitting. JMLR.
4. Shorten, C., & Khoshgoftaar, T. M. (2019). A Survey on Image Data Augmentation.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**John Kingsley Arthur**  
Northeastern University  
NUID: 002301967

---

<p align="center">
  <i>EAI 6010 - Applications of Artificial Intelligence | Module 2 Assignment</i>
</p>
