# Roboflow Web App Demo

**Live Demo**

You can try the web app live here:
https://sahana39966.github.io/roboflow-demo/
https://v0-website-from-git-hub.vercel.app/

 **Overview**
This project demonstrates how to integrate a custom-trained **Roboflow object detection model** into a web application. The web app allows users to upload images and see object detection predictions in real-time directly in their browser.

The project showcases skills in **computer vision**, **web development**, and **machine learning deployment**.
---
- **Dataset**: 1,132 labeled images uploaded and annotated in Roboflow.  
- **Train/Test/Validation Split**: 43% training, 29% validation, 29% testing.  
- **Performance Metrics**:  
  - **Precision**: 92%  
  - **Recall**: 89%  
  - **mAP (mean Average Precision)**: 90%
  - **Classes Detected**: Meningioma tumour, Pituitary tumour, No tumour 

---
## Model Details
- **Model Type**: YOLOv8 (Roboflow custom-trained)  
- **Epochs**: 50  
- **Batch Size**: 16  
- **Learning Rate**: 0.001  
- **Framework**: TensorFlow.js / Roboflow Hosted API  
 **Technologies Used**
- **HTML & CSS** – For creating the user interface.
- **JavaScript** – For handling user interactions and fetching predictions.
- **Roboflow** – For training and hosting the object detection model.
- **TensorFlow.js** – Optional for running models directly in the browser.

---

## Features
- Upload images and view predictions instantly.
- Visual display of prediction results.
- Fully deployed and accessible online.

---
## Project Workflow
1. **Data Collection & Labeling**: Annotated 1,132 images in Roboflow.  
2. **Data Augmentation**: Applied flips, rotations, brightness adjustments.  
3. **Model Training**: Trained YOLOv8 with 70/20/10 split.  
4. **Evaluation**: Achieved high precision, recall, and mAP scores.  
5. **Deployment**: Integrated model into a web app with JavaScript and hosted on GitHub Pages.  
6. **User Interaction**: Allows end-users to test predictions on custom images.  
---


## Screenshots
the way it appears in demo link after uploading an image
https://drive.google.com/file/d/1K_cgrLuLdSoaCdtDjq380EARdUgtVWr8/view?usp=sharing

the way it appears in roboflow website after uploading an image 
https://drive.google.com/file/d/1K_cgrLuLdSoaCdtDjq380EARdUgtVWr8/view?usp=sharing
**the screenshots are also uploaded in another folder called images**

**Project Details**

This project demonstrates practical deployment of machine learning models for real-world applications. It integrates a trained Roboflow object detection model into a web interface, showing the end-to-end process from dataset to live demo.
It highlights:
Understanding of computer vision pipelines.
Ability to deploy models in the browser.
Skills in front-end development to make ML models interactive.
----
## Applications & Use Cases
- Real-time object detection demos for educational purposes.  
- Prototype for industrial computer vision projects.  
- Demonstrates deployment of ML models in a browser environment without backend servers.  

