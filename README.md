Hyperspectral Image Analysis for Land Cover Mapping using Deep Semantic Segmentation

This project focuses on automated land cover classification and change detection from hyperspectral and multispectral satellite imagery using deep semantic segmentation models. The workflow leverages a lightweight U-Net architecture trained on paired image–mask datasets to classify land cover features such as water, land, vegetation, roads, buildings, and unlabeled regions.

🚀 Project Overview

Monitoring Earth’s surface changes is essential for environmental sustainability, urban development, and resource management.
Conventional classification methods using multispectral data often fail to capture subtle spectral variations between land cover types.
This project implements a deep learning–based U-Net segmentation framework capable of learning spatial and spectral features directly from imagery, producing precise, pixel-level classification maps.

🧩 Objectives

Perform semantic segmentation of hyperspectral imagery for accurate land cover mapping.

Detect changes between historical (2010) and recent (2024) satellite images.

Employ deep learning for automated extraction of features like buildings, roads, and vegetation.

Enhance segmentation accuracy using Dice and Focal losses to balance class weights.

🧠 Methodology Workflow

The complete workflow of the project is as follows:

Input Data  →  Resize  →  Convert to Binary Masks  →  Pair Image & Mask
                ↓
             Data Augmentation  →  Train–Validation Split  →  Train U-Net Model  →  Validate & Evaluate


Step-by-step process:

Input Data Preparation

Hyperspectral/multispectral satellite images are collected and resized to uniform dimensions (256×256).

Corresponding label masks are normalized and converted into binary or multi-class representations.

Pairing and Preprocessing

Input images and masks are paired based on filenames for supervised learning.

RGB masks are converted into class-index masks using predefined color mappings:

Water (#E2A929)

Land (#8429F6)

Road (#6EC1E4)

Building (#3C1098)

Vegetation (#FEDD3A)

Unlabeled (#9B9B9B)

Data Augmentation

Performed using Albumentations to increase dataset diversity and robustness through:

Random Cropping

Horizontal/Vertical Flipping

Brightness & Contrast Adjustment

Gamma Correction

RGB Shifts

Dataset Splitting

Data is split into Training (80%) and Validation (20%) sets using train_test_split.

Model Training

A U-Net architecture is trained using the Adam optimizer, combining Dice Loss and Categorical Focal Loss for better class balance.

The model learns spatial-spectral correlations across the dataset for accurate pixel-level classification.

Evaluation & Visualization

Model performance is evaluated using:

Accuracy

Jaccard Coefficient (IoU)

Dice Coefficient

Predicted segmentation maps are visually compared with ground truth to verify performance.

🧮 Model Architecture: U-Net

The U-Net model used in this project follows a lightweight encoder–decoder structure:

Encoder Path (Contracting Path)

Extracts spatial and spectral features using stacked Conv2D → ReLU → MaxPooling2D layers.

Each level doubles the feature channels while reducing spatial dimensions.

Dropout layers prevent overfitting.

Bottleneck Layer

Acts as the deepest feature representation, capturing high-level semantic information.

Decoder Path (Expanding Path)

Utilizes Conv2DTranspose (upsampling) layers to reconstruct spatial details.

Skip connections from encoder layers ensure precise boundary localization.

Output Layer

A final 1×1 convolution layer followed by a Softmax activation generates class-wise probability maps.

The number of output channels equals the total number of land cover classes (6).

Architecture Summary:

Input (256×256×3)
↓
Encoder: Conv2D(16) → Conv2D(32) → Conv2D(64) → Conv2D(128)
↓
Bottleneck: Conv2D(256)
↓
Decoder: Conv2DTranspose → Skip Connections → Conv2D Layers
↓
Output: Conv2D(6, 1×1) + Softmax

⚙️ Technologies Used
Category	Tools / Libraries
Programming Language	Python 3.11
Deep Learning Framework	TensorFlow 2.18 / Keras
Segmentation Library	segmentation-models
Image Processing	OpenCV, Pillow
Data Handling	NumPy, scikit-learn
Visualization	Matplotlib
Data Augmentation	Albumentations
🧾 Evaluation Metrics
Metric	Formula	Description
Accuracy	
𝑇
𝑃
+
𝑇
𝑁
𝑇
𝑃
+
𝑇
𝑁
+
𝐹
𝑃
+
𝐹
𝑁
TP+TN+FP+FN
TP+TN
	​

	Measures overall pixel-wise correctness.
Jaccard Coefficient (IoU)	
𝑇
𝑃
𝑇
𝑃
+
𝐹
𝑃
+
𝐹
𝑁
TP+FP+FN
TP
	​

	Measures intersection-over-union between prediction and ground truth.
Dice Coefficient	
2
𝑇
𝑃
2
𝑇
𝑃
+
𝐹
𝑃
+
𝐹
𝑁
2TP+FP+FN
2TP
	​

	Evaluates spatial overlap accuracy.
Total Loss	Dice Loss + Categorical Focal Loss	Combines class balance and segmentation precision.
📊 Results Summary
Metric	Training	Validation
Accuracy	~85%	~87%
Jaccard Coefficient (IoU)	~0.70	~0.72
Dice Coefficient	~0.80	~0.83

The model effectively segmented multiple land cover classes and successfully detected structural transitions — particularly water-to-building transformations over time.

🌎 Change Detection Module

After segmentation, the model performs temporal change detection between the 2010 and 2024 imagery:

Predicts land cover masks for both years.

Compares class transitions (e.g., Water → Building).

Highlights unauthorized constructions or environmental changes using an overlaid change map.
