# 🛡️ Deep Learning Model Robustness Analysis

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)

**Evaluating the robustness of popular pre-trained image classification models against real-world perturbations**

[Project site](https://cbratkovics.github.io/robust-computer-vision/) · [Repository](https://github.com/cbratkovics/robust-computer-vision) · [Notebook and saved outputs](https://github.com/cbratkovics/robust-computer-vision/blob/main/CNN.ipynb)

---

## 🎯 **Project Overview**

In real-world applications, image classification models encounter various perturbations that can dramatically affect their performance. This project provides a comprehensive robustness analysis of four popular pre-trained models against common image distortions.

### 🔍 **What We Analyzed**
- **4 State-of-the-art Models**: VGG16, ResNet50, DenseNet121, EfficientNetB0
- **10 Real-world Perturbations**: From lighting changes to noise corruption
- **2 Evaluation Metrics**: Prediction consistency + Feature similarity analysis

---

## 🖼️ **Visual Comparison**

### 📸 Original vs Perturbed Images

| Original Image | Applied Perturbations |
|:---:|:---:|
| <img src="./images/justice_league.png" alt="Original" width="300"/> | <img src="./images/perturbated_images.png" alt="Perturbed" width="500"/> |

---

## 🏗️ **Model Architecture Overview**

| Model | Type | Parameters | ImageNet Top-5 Accuracy |
|:---:|:---:|:---:|:---:|
| **VGG16** | Deep CNN | 138M | 90.1% |
| **ResNet50** | Residual Network | 25.6M | 92.1% |
| **DenseNet121** | Dense Connectivity | 8.0M | 93.6% |
| **EfficientNetB0** | Efficient Architecture | 5.3M | 93.3% |

### 🎨 **Why These Models?**
- ✅ **Architectural Diversity**: Different design philosophies
- ✅ **Consistent Input**: All use 224×224 pixel images
- ✅ **ImageNet Pre-training**: Fair comparison baseline
- ✅ **Industry Relevance**: Widely used in production

---

## 🔬 **Perturbation Test Suite**

We applied **10 carefully selected perturbations** that mirror real-world scenarios:

| 🌟 **Lighting & Quality** | 🔄 **Geometric** | 📡 **Noise** |
|:---:|:---:|:---:|
| Increased Brightness | 90° Rotation | Random Noise |
| Increased Contrast | Horizontal Flip | Salt & Pepper Noise |
| Gaussian Blur | Vertical Flip | |
| Defocus Blur | | |
| Fog Effect | | |

---

## 📊 **Results & Findings**

### 🏆 **Prediction Consistency Champions**

| 🥇 **Rank** | **Model** | **Consistency Score** | **Performance** |
|:---:|:---:|:---:|:---:|
| 1️⃣ | **DenseNet121** | **90%** | 🟢 Excellent |
| 2️⃣ | **VGG16** | **40%** | 🟡 Moderate |
| 3️⃣ | **EfficientNetB0** | **20%** | 🟠 Poor |
| 4️⃣ | **ResNet50** | **0%** | 🔴 Failed |

### 📈 **Feature Similarity Analysis**

| **Model** | **Cosine Similarity** | **Euclidean Similarity** | **Overall Robustness** |
|:---:|:---:|:---:|:---:|
| **DenseNet121** | **0.65** 🥇 | **0.94** 🥈 | 🟢 **Most Robust** |
| **VGG16** | **0.62** 🥈 | **0.91** 🥉 | 🟡 Moderate |
| **ResNet50** | **0.47** 🥉 | **0.95** 🥇 | 🟠 Inconsistent |
| **EfficientNetB0** | **0.27** | **0.85** | 🔴 Least Robust |

---

## 🎯 **Key Insights**

### 🏅 **The Winner: DenseNet121**

> **DenseNet121** emerged as the clear winner, demonstrating exceptional robustness across all metrics.

**🔍 What makes DenseNet121 special?**
- ✅ **90% Prediction Consistency** - Only changed predictions on 1 out of 10 perturbations
- ✅ **Highest Cosine Similarity** - Feature representations remain stable
- ✅ **Strong Euclidean Performance** - Consistent feature magnitude preservation
- ✅ **Dense Connectivity** - Information flows efficiently through skip connections

### 🚨 **The Surprise: ResNet50**

Despite having **excellent feature similarity (0.95 Euclidean)**, ResNet50 **failed completely** in prediction consistency (0%). This reveals a critical insight:

> **Feature stability ≠ Prediction robustness**

---

## 🛠️ **Technical Implementation**

### 🔧 **Core Functions**

```python
# Key implementation highlights
ptb_apply()          # Applies perturbations systematically
extract_features()   # Extracts intermediate feature maps
cosine_eval()       # Computes cosine similarity metrics
euclidean_eval()    # Computes euclidean distance metrics
```

### 📦 **Dependencies**
- **TensorFlow/Keras**: Model loading and inference
- **Pillow (PIL)**: Image perturbation pipeline
- **NumPy**: Numerical computations
- **Matplotlib**: Visualization and plotting

---

## 🚀 **Quick Start**

```bash
# Clone the repository
git clone https://github.com/cbratkovics/robust-computer-vision.git
cd robust-computer-vision

# Install dependencies
python -m pip install jupyterlab tensorflow pillow scipy numpy matplotlib

# Run the analysis
jupyter lab CNN.ipynb
```

---

## 🔮 **Future Enhancements**

| 🎯 **Planned Improvements** |
|:---:|
| 📊 **Multi-image Dataset** - Expand beyond single image testing |
| 🎭 **Adversarial Perturbations** - Include adversarial attack scenarios |
| 🧪 **Additional Models** - Test Vision Transformers and modern architectures |
| 📱 **Real-time Demo** - Interactive web application for live testing |
| 📈 **Automated Reporting** - Generate comprehensive analysis reports |

---

## 🤝 **Contributing**

We welcome contributions! Please feel free to:
- 🐛 Report bugs or issues
- 💡 Suggest new perturbations to test
- 🔧 Improve the analysis methodology
- 📚 Enhance documentation

---

## 📄 **License**

The project declares the MIT License.

---

**Created with ❤️ by [Christopher Bratkovics](https://github.com/cbratkovics)**

⭐ **Star this repo if you found it helpful!** ⭐

[![GitHub stars](https://img.shields.io/github/stars/cbratkovics/robust-computer-vision.svg?style=social&label=Star)](https://github.com/cbratkovics/robust-computer-vision)
[![GitHub forks](https://img.shields.io/github/forks/cbratkovics/robust-computer-vision.svg?style=social&label=Fork)](https://github.com/cbratkovics/robust-computer-vision)
