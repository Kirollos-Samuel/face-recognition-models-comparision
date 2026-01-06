# Face Recognition: Comparing Deep Learning Models

A comprehensive comparison project evaluating three pre-trained deep learning models for face recognition: **VGG16 (VGGFace)**, **DeepFace**, and **FaceNet**.

## 📋 Project Overview

This project implements and compares the performance of three state-of-the-art face recognition models:
- **VGGFace (VGG16)**: Pre-trained VGG16 architecture adapted for face recognition
- **DeepFace**: A lightweight face recognition framework
- **FaceNet**: Google's face recognition model using triplet loss

## 🗂️ Project Structure

```
.
├── Deep Face Model/          # DeepFace implementation
│   ├── deepface(5).ipynb     # DeepFace training and evaluation notebook
│   ├── FaceFeatures.csv      # Extracted face features
│   └── requirements.txt      # Dependencies for DeepFace
│
├── FaceNet/                  # FaceNet implementation
│   ├── recognition_service.py # Face recognition service using FaceNet
│   ├── facenet_finetuned.weights.h5  # Fine-tuned FaceNet weights
│   ├── face_embeddings_classes.npz   # Face embeddings and classes
│   ├── svc_model.pkl         # Support Vector Classifier model
│   └── haarcascade_frontalface_default.xml  # Haar Cascade for face detection
│
├── VGGFace model/            # VGGFace implementation
│   ├── VGGFace2 Finall.ipynb # VGGFace training and evaluation notebook
│   ├── vgg_face_weights.h5   # VGGFace model weights
│   └── data/                 # Training data (face images organized by person)
│
└── requirements.txt          # Consolidated project dependencies
```

## 🚀 Setup Instructions

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Project
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On Linux/Mac
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download model weights and data**
   
   **Note:** Due to file size limitations, model weights and training data are excluded from git (see `.gitignore`). You have two options:
   
   **Option A: Use Git LFS (for large files)**
   ```bash
   git lfs install
   git lfs track "*.h5" "*.pkl" "*.npz"
   git add .gitattributes
   ```
   
   **Option B: Download separately**
   - **FaceNet**: Download pre-trained weights and place them in the `FaceNet/` directory
   - **VGGFace**: Download VGGFace weights and place them in `VGGFace model/`
   - **Data**: Organize your face recognition dataset in the `VGGFace model/data/` directory with subdirectories for each person
   - **Haar Cascade**: Download `haarcascade_frontalface_default.xml` from [OpenCV repository](https://github.com/opencv/opencv/tree/master/data/haarcascades)

## 📚 Usage

### DeepFace Model

1. Navigate to the `Deep Face Model/` directory
2. Open `deepface(5).ipynb` in Jupyter Notebook
3. Follow the notebook cells to train and evaluate the model

### FaceNet Model

The FaceNet implementation includes a recognition service that can be integrated into applications:

```python
from FaceNet.recognition_service import recognize_face_from_image
import cv2

# Load an image
image = cv2.imread('path_to_image.jpg')

# Recognize face
result = recognize_face_from_image(image)
print(f"Recognized: {result}")
```

### VGGFace Model

1. Navigate to the `VGGFace model/` directory
2. Open `VGGFace2 Finall.ipynb` in Jupyter Notebook
3. Ensure your data is organized in the `data/` directory
4. Run the notebook cells to train and evaluate the model

## 📊 Results

The project includes detailed comparison reports:
- `Comparing-Deep-Learning-Models-for-Face-Recognition.pdf` - Full project report
- `ECE241 Two pre-trained Models Comparision (VGG16 DeepFace).pdf` - Model comparison analysis
- `ECEN305 Project Report.pdf` - Technical project report

## 🛠️ Technologies Used

- **TensorFlow/Keras**: Deep learning framework
- **OpenCV**: Image processing and face detection
- **scikit-learn**: Machine learning utilities (SVC, LabelEncoder)
- **DeepFace**: Face recognition library
- **NumPy/Pandas**: Data manipulation
- **Matplotlib/Seaborn**: Visualization

## 📝 Requirements

See `requirements.txt` for a complete list of dependencies. Key packages include:
- tensorflow
- opencv-python
- deepface
- keras-facenet
- scikit-learn
- pandas
- numpy
- matplotlib
- jupyter

## ⚠️ Important Notes

- **Model Weights**: Large model weight files (`.h5`, `.pkl`, `.npz`) are excluded from git due to size. Download them separately or use Git LFS (see installation instructions above).
- **Data**: Training data is not included in the repository. Organize your dataset following the structure shown in `VGGFace model/data/` (each person in a separate subdirectory).
- **Hardware**: Training deep learning models requires significant computational resources (GPU recommended for faster training).
- **File Exclusions**: The following are excluded via `.gitignore`:
  - Model weights (`.h5`, `.pkl`, `.npz`, `.weights`)
  - Training data directories
  - Python cache files (`__pycache__/`)
  - Jupyter notebook checkpoints
  - Virtual environments

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

- Project developed for Computer Systems course (ECEN305/ECE241)

## 🙏 Acknowledgments

- VGGFace model architecture
- DeepFace framework
- FaceNet (Google)
- OpenCV community

