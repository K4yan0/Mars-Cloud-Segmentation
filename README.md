# ☁️ Martian Cloud Segmentation: Precise U-Net Delineation

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Stack](https://img.shields.io/badge/Stack-UNet_|_PyTorch_|_PIL_|_NumPy-orange)
![License](https://img.shields.io/badge/License-MIT-green)

This project implements a **U-Net** Convolutional Neural Network (CNN) for **semantic segmentation** to automatically detect and delineate fine cloud structures in the Martian atmosphere.

The model is trained on annotated images derived from the "Cloudspotting on Mars" citizen science initiative, utilizing data from the **Mars Reconnaissance Orbiter (MRO)** camera.

---

## 🎯 Project Objective

The primary goal is pixel-wise classification to accurately map the boundaries of Martian clouds.

1.  **Task:** Semantic Segmentation of Martian atmospheric images (binary classification: Cloud vs. Background).
2.  **Model:** Custom 2D U-Net architecture, optimized for precise boundary detection using **Skip Connections**.
3.  **Data Challenge:** Overcoming severe **class imbalance** (clouds are rare) inherent in planetary data, addressed using specialized loss functions (e.g., BCE + Dice Loss).

---

## 💻 Installation and Running

This project requires `Python 3.10` or higher. A virtual environment (`venv`) is strongly recommended for dependency isolation.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/](https://github.com/)[YOUR_USERNAME]/mars-cloud-segmentation.git
    cd mars-cloud-segmentation
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    # Linux/macOS
    source venv/bin/activate
    # Windows (PowerShell)
    .\venv\Scripts\Activate.ps1
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Data Preparation (Crucial Pre-step):**
    Before training, run the mask generation script/notebook to convert raw Zooniverse coordinates into binary masks, populating the `data/processed/` directory.

5.  **Run the Training Script:**
    ```bash
    python src/main/train.py --epochs 50 --batch_size 8
    ```

---

## 📖 Process Workflow

The project follows a standard deep learning pipeline, emphasizing data preparation due to the citizen science labeling format.

### 1. Data Preparation (`notebooks/1.0-EDA_Data_Exploration.ipynb`)
* **Acquisition:** Accessing raw MRO images and Zooniverse annotation data (CSV/JSON).
* **Mask Generation:** Crucial step involving parsing raw coordinates and **rasterizing** them onto a canvas to create pixel-perfect binary masks (`image_id_mask.png`).
* **EDA:** Analysis of class imbalance (Cloud vs. Background ratio) and visualization of mask alignment.

### 2. Model Training (`src/main/train.py`)
* Instantiates the U-Net architecture defined in `src/models/unet_model.py`.
* Uses a custom PyTorch `Dataset` to handle the (Image, Mask) pairs.
* Implements a training loop with validation and checkpoint saving based on the best validation loss.

### 3. Inference (`app.py`)
* Loads the best trained model (`unet_mars_cloud_best.pth`).
* Provides a class (`MarsCloudInference`) to take a new Martian image, preprocess it, generate a cloud mask prediction, and **overlay the mask** onto the original image for visual validation.

---

## 🗂️ Repository Structure

```bash
mars-cloud-segmentation/
|
+-- .gitignore
+-- LICENSE
+-- README.md 
+-- app.py              # Inference and visualization script
+-- requirements.txt    # Project dependencies
|
+-- data/
|    +-- raw/           # Source MRO images, Zooniverse annotations
|    \-- processed/     # Aligned (Image, Mask) pairs
|
+-- notebooks/
|    \-- 1.0-EDA_Data_Exploration.ipynb 
|
+-- checkpoints/
|    \-- unet_mars_cloud_best.pth # Saved model weights
|
+-- src/
|    +-- main/
|    |    \-- train.py            # Main training loop
|    +-- models/
|    |    \-- unet_model.py       # U-Net Architecture Definition
|    \-- utils/
|        \-- dataset.py           # PyTorch Dataset/DataLoader logic
|
\-- output/
    \-- segmentation_example.png
````
## 📄 License
This project is released under the Apache-2.0.