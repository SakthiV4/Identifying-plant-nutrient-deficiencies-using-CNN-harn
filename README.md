# NutriScan

### Core Functionality
* **Automated Diagnosis:** Instant classification of leaf health using Convolutional Neural Networks (CNN).
* **Nutrient Targeting:** Specifically identifies **Nitrogen (N)**, **Phosphorus (P)**, and **Potassium (K)** deficiencies.
* **Crop Support:** Optimized for rice and spinach leaf analysis.

---

### Dataset Specifications
The model is trained on a specialized dataset of agricultural leaf imagery, focused on detecting physiological stress caused by nutrient imbalances.

* **Target Crops:** Rice (*Oryza sativa*) and Spinach (*Spinacia oleracea*).
* **Format:** RGB images standardized to 224x224 pixels.
* **Augmentation:** Includes rotation, zooming, and flipping to ensure model robustness across various lighting and orientation conditions.

---

### Technical Stack
* **Frameworks:** TensorFlow / Keras (Model training)
* **Image Processing:** OpenCV, Pillow
* **Data Science:** NumPy, Pandas, Matplotlib
* **Model:** Custom CNN architecture trained for plant pathology.

---

### Workflow & Logic
1. **Image Acquisition:** The system accepts high-resolution leaf imagery for diagnostic processing.
2. **Preprocessing:** Data is normalized and resized to match the input layer requirements of the neural network.
3. **Inference:** The CNN extracts spatial features to identify specific visual markers such as chlorosis (yellowing), necrosis (death of tissue), or stunted growth patterns.
4. **Nutrient Regulation:** The system outputs the specific deficiency detected to facilitate precise nutrient adjustment in hydroponic systems.

---

### Classification Categories
| Status | Visual Indicators Analyzed |
| :--- | :--- |
| **Healthy** | Consistent chlorophyll distribution, turgid leaf structure. |
| **Nitrogen (N)** | General chlorosis (yellowing) starting from older leaves. |
| **Phosphorus (P)** | Dark green pigmentation with purple or reddish tints. |
| **Potassium (K)** | Marginal scorching and browning of leaf edges. |

---

### License
This project is licensed under the MIT License.
