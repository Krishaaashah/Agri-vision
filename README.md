#  Agri-Vision: A Dual-Task CNN System for Automated Crop Monitoring and Health Assessment

Agri-Vision is a deep learning–based precision agriculture system designed to automate **crop health monitoring** and **weed detection** using computer vision. The project employs a **dual-model CNN architecture** to accurately identify plant diseases and distinguish crops from weeds, enabling scalable and real-world agricultural deployment.

---

##  Problem Statement
Traditional agricultural monitoring relies heavily on manual inspection, which is:
- Labor-intensive
- Error-prone
- Not scalable for large farms

Plant diseases and weed infestations account for significant crop losses worldwide. Agri-Vision addresses this challenge by providing an **automated, accurate, and efficient AI-based solution**.

---

##  Project Objectives
- Classify **38 plant diseases and healthy conditions** across 14 crop types  
- Detect and classify **soybean crops, weeds, and soil** for navigation and targeted weeding  
- Build a **modular and scalable deep learning pipeline** suitable for real-world deployment  

---

##  System Architecture
Agri-Vision uses a **Dual-Task, Dual-Model architecture**:

### 1️ DiseaseNet (Micro-Level Analysis)
- Task: Plant disease classification  
- Classes: 38  
- Dataset: *New Plant Diseases Dataset (Augmented)*  
- Model: **EfficientNet-B0 (Transfer Learning)**  

### 2️ WeedNet (Macro-Level Field Analysis)
- Task: Crop, weed, and soil classification  
- Classes: Soybean, Broadleaf Weed, Grass Weed, Soil  
- Dataset: *Weed Detection in Soybean Crops*  
- Model: **EfficientNet-B0 (Transfer Learning)**  

This specialization improves accuracy, stability, and scalability compared to a single multi-task model.

---

##  Datasets Used
- **New Plant Diseases Dataset (Augmented)**  
  - 87,000+ images  
  - 38 disease & healthy classes  

- **Weed Detection in Soybean Crops**  
  - 15,000+ field images  
  - 4 navigation classes  

---

##  Methodology
- Exploratory Data Analysis (EDA)
- Image preprocessing & normalization
- Transfer learning using EfficientNet-B0
- Separate training for disease and weed tasks
- Evaluation using accuracy, precision, and recall

---

##  Results
- **Plant Disease Classification Accuracy:** ~98% (projected)  
- **Weed & Crop Classification Accuracy:** ~95%  
- High precision and recall, indicating robust and deployment-ready models  

---

##  Applications
- Precision agriculture
- Drone-based crop monitoring
- Autonomous weed detection & targeted spraying
- Reduced pesticide usage and increased yield

---

##  Future Scope
- Real-world deployment on drones or edge devices (Jetson Nano)
- Transition from classification to **object detection (YOLO)**
- Multi-task learning (shared backbone with dual heads)
- Integration with real-time field monitoring systems

---

##  Tech Stack
- Python  
- TensorFlow / Keras  
- EfficientNet-B0  
- NumPy, Matplotlib  
- Jupyter Notebook  

---

⭐ If you like this project, consider giving it a star!
