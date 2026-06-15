# Deep Vision Analytics: Cat vs. Dog Classification Node

[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Gradio](https://img.shields.io/badge/UI-Gradio-orange)](https://gradio.app/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)

An end-to-end production-grade computer vision pipeline utilizing **Transfer Learning** to execute high-accuracy binary image classification. The architecture leverages pre-trained feature maps optimized on the ImageNet dataset and exposes a clean graphical web application wrapper for real-time inference checks.

---

## 🚀 Key Engineering Features

- **Advanced Transfer Learning Base:** Integrated **MobileNetV2** as a frozen convolutional feature extractor node to preserve computational constraints while updating specific classification dense units.
- **Dynamic In-Memory Augmentation:** Configured robust real-time image transformation layers (rotation, shear, zoom, and horizontal flips) to enforce high structural variance and mitigate model overfitting.
- **Production-Ready UI Interface:** Engineered a high-fidelity, custom dark-themed **Gradio Web Interface** capable of real-time image matrix preprocessing and algorithmic runtime evaluation.
- **Optimization Callbacks:** Integrated `EarlyStopping` and `ReduceLROnPlateau` mechanisms to dynamically monitor convergence trends and prevent exploding gradients.

---

## 🛠️ System Architecture & Tech Stack

- **Core Engine:** TensorFlow 2.x / Keras Neural Networks
- **Pipeline Processing:** Image Data Generators (Normalizations & Spatial Splits)
- **Deployment Dashboard:** Gradio Application Web Server
- **Analytics Visuals:** Matplotlib Engine & Seaborn Core Diagnostics
- **Metrics Computation:** Scikit-Learn Validation Tensors (Confusion Matrix & Classification Reports)

---

## 📊 Performance Metrics Summary

The model achieved highly stable convergence logs across active validation matrix evaluation subsets:
- **Total Network Node Parameters:** 2,422,081
- **Trainable Output Weights:** 164,097
- **Inference Latency Target:** Low millisecond ($ms$) execution brackets, making it highly optimized for live remote edge application tracking.

---
