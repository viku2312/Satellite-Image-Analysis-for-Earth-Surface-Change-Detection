# Satellite-Image-Analysis-for-Earth-Surface-Change-Detection
CNN-U-Net based Satellite Image Analysis For Earth Surface Change Detection using Flask and PyTorch

A Deep Learning-based Satellite Image Change Detection System that detects and visualizes changes between two satellite images captured at different time periods using a CNN-U-Net architecture. The system provides an interactive Flask web application for image upload, automated analysis, graphical visualization, and AI-generated summaries.

---

## 📌 Project Overview

Satellite imagery is widely used for monitoring environmental changes, urban development, deforestation, water body variations, and disaster assessment.

This project compares two satellite images (Before and After) and automatically identifies changed regions using a CNN-based U-Net segmentation model.

The detected changes are visualized through:

- Binary Change Mask
- Overlay Visualization
- Change Percentage Calculation
- Change Distribution Analysis
- Model Accuracy Graph
- AI Generated Summary

---

## 🚀 Key Features

✅ Satellite Image Change Detection

✅ CNN-U-Net Deep Learning Model

✅ Binary Mask Generation

✅ Overlay Visualization

✅ Change Percentage Calculation

✅ Pie Chart Analysis

✅ Accuracy Analysis

✅ AI-Based Summary Generation

✅ Flask Web Integration

✅ Interactive User Interface

---

## 🛠️ Technologies Used

### Programming Languages
- Python
- HTML
- CSS

### Libraries & Frameworks
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- Flask

### Deep Learning
- CNN (Convolutional Neural Network)
- U-Net Architecture

---

## 🧠 Model Architecture

The project uses a CNN-based U-Net architecture.

### Encoder
The encoder extracts important spatial features from satellite images using:

- Convolution Layers
- ReLU Activation
- Max Pooling

### Decoder
The decoder reconstructs the segmented image using:

- Upsampling
- Skip Connections
- Convolution Layers

### Output Layer
The final layer uses Sigmoid Activation to generate a pixel-level probability map representing changed and unchanged regions.

---

## 🔄 Project Workflow

```text
Input Satellite Images
          │
          ▼
Image Preprocessing
(Resize + Normalize)
          │
          ▼
CNN-U-Net Model
          │
          ▼
Feature Extraction
          │
          ▼
Change Detection
          │
          ▼
Binary Mask Generation
          │
          ▼
Overlay Creation
          │
          ▼
Graph Analysis
          │
          ▼
AI Summary Generation
          │
          ▼
Result Display on Flask Website
```

---

## 📊 Outputs Generated

### 1️⃣ Binary Mask
Displays detected changed regions in white and unchanged regions in black.

### 2️⃣ Overlay Result
Highlights changed regions on the original satellite image.

### 3️⃣ Change Distribution Chart
Displays distribution of detected land changes.

### 4️⃣ Accuracy Graph
Shows model performance and accuracy metrics.

### 5️⃣ AI Summary
Automatically generates textual interpretation of detected changes.

---

## 🌐 Web Application

The deep learning model is integrated with a Flask web application.

### User Workflow

1. Upload Before Image
2. Upload After Image
3. Click Detect Change
4. Model Prediction
5. Visualization Generation
6. AI Summary Display

---

## 📷 Screenshots

### Home Page

<img width="1919" height="1019" alt="Screenshot 2026-06-03 165008" src="https://github.com/user-attachments/assets/12430c02-f04b-45f2-ae76-f5719cb59c65" />


### Result Page

<img width="1919" height="1016" alt="Screenshot 2026-06-03 165123" src="https://github.com/user-attachments/assets/81c460f5-c27c-42fb-ab05-20a82ae5de90" />

<img width="1916" height="1017" alt="Screenshot 2026-06-03 165138" src="https://github.com/user-attachments/assets/b2808ffa-7109-4964-8f7d-c18550f1d968" />

---

## Performance Metrics

Accuracy

Precision

Recall

F1 Score

IoU

| Metric   | Value |
| -------- | ----- |
| Accuracy | 88%   |
| IoU      | 0.82  |
| F1 Score | 0.85  |


## 📁 Project Structure

```text
Satellite-Image-Analysis-for-Earth-Surface-Change-Detection

│
├── code
│   ├── app.py
│   ├── train_cnn_unet.py
│   ├── test_prediction.py
│   ├── evaluate_metrics.py
│   ├── overlay_prediction.py
│   ├── visualize_predictions.py
│   ├── templates
│   └── static
│
├── dataset
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ⚙️ Installation

Clone Repository

```bash
git clone https://github.com/viku2312/Satellite-Image-Analysis-for-Earth-Surface-Change-Detection.git
```

Move into Project Folder

```bash
cd Satellite-Image-Analysis-for-Earth-Surface-Change-Detection
```

Install Dependencies

```bash
pip install -r requirements.txt
```

Run Application

```bash
python app.py
```

---

## 📈 Applications

- Urban Expansion Monitoring
- Environmental Change Detection
- Deforestation Analysis
- Land Use Monitoring
- Water Body Analysis
- Disaster Assessment
- Smart City Planning

---

## 🔮 Future Scope

- Real-Time Satellite API Integration
- Automatic Location Detection
- Google Earth Engine Integration
- Transformer-Based Change Detection Models
- Cloud Deployment
- GIS Integration

---

## 📌 Model File

The trained model file (`trained_unet.pth`) is not included in this repository due to GitHub file size limitations.

---

## 👨‍💻 Developer

**Vivek Kumar**

**Shakti**

**Sushma Yadav**

**Vivek Srivas**

B.Tech Information Technology

Satellite-Image-Analysis-for-Earth-Surface-Change-Detection

---

## ⭐ Repository Support

If you found this project useful, please consider giving it a ⭐ on GitHub.
