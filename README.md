# Face Shape Detection using Vision Transformer (ViT)

## 📌 Project Overview
This project implements an **AI-based face shape detection system** using a **Vision Transformer (ViT Base, patch16, 224)** model. The system automatically detects a face
from an input image, crops it, and classifies the face into predefined face shape categories.

Instead of using a traditional Convolutional Neural Network (CNN), this project uses **ViT Base (patch16)**, which captures global image features more effectively and generalizes
better. The model achieved **92% validation accuracy**, demonstrating strong performance on unseen data.

---

## ✨ Key Features
- Automatic face detection and cropping
- Face shape classification using Vision Transformer
- Confidence score for predictions
- Robust handling of real-world images
- Fallback cropping when face detection fails

---

## 🛠 Technologies Used
- Python  
- PyTorch  
- Vision Transformer (ViT Base – patch16 224)  
- Hugging Face Transformers  
- MTCNN (Face Detection)  
- Pillow (PIL)  

---

## ⚙ How the System Works
1. An image is provided as input.
2. **MTCNN** detects and crops the face region.
3. The cropped face is resized to **224 × 224**.
4. The image is processed using the **ViT image processor**.
5. The trained ViT model predicts the face shape.
6. The predicted face shape and confidence score are returned.

---

## 🧠 Model Details
- Model Architecture: Vision Transformer (ViT Base)
- Patch Size: 16 × 16
- Input Resolution: 224 × 224
- Validation Accuracy: **92%**
- Face Shape Classes:
  - Heart  
  - Oblong  
  - Oval  
  - Round  
  - Square  

---

