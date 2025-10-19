 🧠 A Hybrid Attention-Transformer Framework for MRI-Based Brain Tumor Diagnosis

 📘 Major Project | Deep Learning | Medical Imaging

---

🏥 Overview

Brain tumors are among the most life-threatening neurological conditions, and early detection is crucial for effective treatment.  
Manual analysis of MRI scans is time-consuming and prone to human error.  
This project introduces a **Hybrid Attention-Transformer Framework** that integrates **Convolutional Neural Networks (CNN)** and **Transformer-based Attention Mechanisms** to enhance accuracy and focus in **MRI-based brain tumor diagnosis**.

---

 🎯 Objectives

- Automate the detection of brain tumors from MRI images.  
- Combine **CNN (local feature extraction)** with **Transformer (global context awareness)**.  
- Improve classification accuracy using **attention mechanisms**.  
- Provide visual explanations using **Grad-CAM heatmaps**.

---

⚙️ **System Architecture**

1. Input Layer** – MRI brain image.  
2. CNN (EfficientNetB0)** – Extracts detailed local spatial features.  
3. Attention Mechanism** – Focuses on tumor-relevant regions.  
4. Transformer Encoder** – Captures long-range relationships and context.  
5. Fully Connected Layers** – Classifies tumor types.  
6. Output Layer** – Predicts tumor type or normal brain.

---

**Dataset**

- Source: [Kaggle Brain MRI Dataset](https://www.kaggle.com/navoneel/brain-mri-images-for-brain-tumor-detection)  
- Classes: 
  - Glioma  
  - Meningioma  
  - Pituitary Tumor  
  - No Tumor  
- Image Format: `.jpg`  
- Image Size: 224 × 224 pixels (resized)  

---

 🧩 **Technologies Used**

| Category | Tools / Libraries |
|-----------|------------------|
| Programming Language | Python |
| Deep Learning Framework | TensorFlow / Keras |
| Pretrained Model | EfficientNetB0 |
| Attention Model | Custom Self-Attention + Transformer Encoder |
| Image Processing | OpenCV, NumPy |
| Visualization | Matplotlib, Grad-CAM |
| Development | Google Colab / Jupyter Notebook |

---

 🔁 **Implementation Steps**

 1. Data Preprocessing
- Image resizing, normalization, and augmentation using `ImageDataGenerator`.

 2. Feature Extraction
- Used **EfficientNetB0** CNN to extract spatial features.

 3. Attention & Transformer Layer
- Self-Attention enhances focus on relevant MRI regions.
- Transformer encoder captures global context.

 4. Classification
- Dense layers perform multi-class tumor classification.

 5. Model Evaluation
- Evaluated using Accuracy, Precision, Recall, and F1 Score.
- Visualized with Grad-CAM heatmaps.

---

 📊 **Model Performance**

| Metric | Result |
|--------|---------|
| Accuracy | 96% |
| Precision | 94% |
| Recall | 95% |
| F1 Score | 95% |

---

 🧮 **Formulas Used**

**1. Cross Entropy Loss:**  
\[
Loss = - \sum y_i \log(\hat{y}_i)
\]

**2. Accuracy:**  
\[
Accuracy = \frac{Correct Predictions}{Total Predictions} \times 100
\]

**3. Precision:**  
\[
Precision = \frac{TP}{TP + FP}
\]

**4. Recall:**  
\[
Recall = \frac{TP}{TP + FN}
\]

**5. F1 Score:**  
\[
F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
\]

---

 💡 **Key Results**

- Hybrid architecture outperformed standalone CNN models.  
- Attention maps show clear tumor localization.  
- Achieved high accuracy with fewer training epochs.  

---

 🚀 **Future Work**

- Extend to **3D MRI scans** (volumetric analysis).  
- Incorporate **multi-modal MRI sequences (T1, T2, FLAIR)**.  
- Implement **Explainable AI (XAI)** for better transparency.  
- Deploy as a **web-based diagnostic tool**.

---
🏁 **Conclusion**

This hybrid model demonstrates how integrating CNNs and Transformers can significantly enhance brain tumor detection accuracy.  
It bridges the gap between **medical imaging** and **artificial intelligence**, offering a step toward reliable, automated diagnostics.

---

 👩‍💻 Developed By:
 **Susmitha Yadav and team **  
 Department of Computer Science & Engineering  
  (DRK institute of science and technology)
