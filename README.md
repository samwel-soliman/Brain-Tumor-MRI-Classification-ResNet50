# Brain Tumor MRI Classification: ResNet50 vs Feature Extraction

A comparative deep learning project for image classification using **Brain Tumor MRI** as the main dataset.
The project compares two approaches:

1. **DL-Based Feature Extraction + Machine Learning Classifiers**
2. **End-to-End Deep Learning Fine-Tuning**

It also includes two bonus experiments:

* **EfficientNet-B0** on the Brain Tumor MRI dataset
* **ResNet50 on CIFAR-10** as an extra dataset experiment

---

## Project Overview

The main goal of this project is to compare the performance of traditional machine learning classifiers using deep features against end-to-end CNN fine-tuning.

The main dataset is the **Brain Tumor MRI dataset**, containing four classes:

* Glioma
* Meningioma
* No Tumor
* Pituitary

The primary model used is **ResNet50**, pre-trained on ImageNet.

---

## Datasets

### 1. Brain Tumor MRI Dataset

| Item            | Description                             |
| --------------- | --------------------------------------- |
| Domain          | Medical Image Classification            |
| Classes         | Glioma, Meningioma, No Tumor, Pituitary |
| Train Size      | 5,054 images                            |
| Validation Size | 1,080 images                            |
| Test Size       | 1,080 images                            |
| Main Model      | ResNet50                                |
| Bonus Model     | EfficientNet-B0                         |

### 2. CIFAR-10 Dataset

| Item                  | Description                   |
| --------------------- | ----------------------------- |
| Domain                | General Object Classification |
| Classes               | 10 classes                    |
| Original Image Size   | 32 × 32 × 3                   |
| Train Split Used      | 40,000 images                 |
| Validation Split Used | 10,000 images                 |
| Test Set              | 10,000 images                 |
| Model                 | ResNet50                      |
| Input Size Used       | 160 × 160                     |

---

## Methodology

### Approach 1: ResNet50 Feature Extraction + ML

In this approach, ResNet50 was used as a fixed feature extractor.
The extracted feature vectors were passed to traditional machine learning classifiers:

* Linear Support Vector Machine (SVM)
* Logistic Regression

### Approach 2: ResNet50 End-to-End Fine-Tuning

In this approach, ResNet50 was fine-tuned as a complete deep learning classifier.
The final classifier layers were trained first, followed by fine-tuning deeper ResNet50 layers.

### Bonus Model: EfficientNet-B0

EfficientNet-B0 was trained and fine-tuned on the Brain Tumor MRI dataset as an additional CNN architecture.

### Bonus Dataset: CIFAR-10

ResNet50 was also evaluated on CIFAR-10 to test the model on a different image classification domain.

---

## Results

### Brain Tumor MRI Results

| Experiment  | Model / Method                          | Accuracy | Precision | Recall | F1-score |
| ----------- | --------------------------------------- | -------: | --------: | -----: | -------: |
| Approach 1  | ResNet50 Features + SVM                 |   93.52% |    93.55% | 93.52% |   93.50% |
| Approach 1  | ResNet50 Features + Logistic Regression |   90.65% |    90.68% | 90.65% |   90.61% |
| Approach 2  | ResNet50 End-to-End                     |   97.60% |    97.67% | 97.60% |   97.60% |
| Bonus Model | EfficientNet-B0                         |   97.13% |    97.13% | 97.13% |   97.12% |

### CIFAR-10 Result

| Dataset  | Model               | Accuracy | Precision | Recall | F1-score |
| -------- | ------------------- | -------: | --------: | -----: | -------: |
| CIFAR-10 | ResNet50 End-to-End |   92.00% |    92.00% | 92.00% |   92.00% |

---

## Key Insights

* End-to-end ResNet50 fine-tuning achieved the best performance on the Brain Tumor MRI dataset.
* ResNet50 feature extraction with Linear SVM achieved strong performance and can be useful when computational resources are limited.
* EfficientNet-B0 achieved competitive performance close to ResNet50.
* CIFAR-10 results show that ResNet50 can generalize to a different image classification domain.

---

## Repository Structure

```text
Brain-Tumor-MRI-Classification-ResNet50/
│
├── notebooks/
│   ├── Brain_Tumor_MRI_ResNet50_EfficientNet.ipynb
│   └── CIFAR_10_ResNet50.ipynb
│
├── results/
│   ├── confusion_matrices/
│   ├── training_curves/
│   └── comparison_charts/
│
├── report/
│   └── Deep_Learning_Project_Report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Brain-Tumor-MRI-Classification-ResNet50.git
cd Brain-Tumor-MRI-Classification-ResNet50
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open notebooks

```bash
jupyter notebook
```

Then run the notebooks inside the `notebooks/` folder.

---

## Technologies Used

* Python
* PyTorch
* TensorFlow / Keras
* Torchvision
* Scikit-learn
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Google Colab

---

## References

1. K. He, X. Zhang, S. Ren, and J. Sun, “Deep Residual Learning for Image Recognition,” CVPR, 2016.
2. M. Tan and Q. V. Le, “EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks,” ICML, 2019.
3. A. Krizhevsky, “The CIFAR-10 Dataset,” University of Toronto.
4. M. Nickparvar, “Brain Tumor MRI Dataset,” Kaggle.

---

## License

This project is created for academic purposes as part of a Deep Learning course.

