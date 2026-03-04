# Brain Tumor Segmentation Using UNET

This repository contains a comprehensive Jupyter Notebook for performing **brain tumor segmentation** using a U-Net model with a Dice coefficient of 89.6%. The notebook demonstrates data preprocessing, model training, and evaluation steps, along with visualization of results.

## Features

- **Data Preprocessing**: Handles medical image data (e.g., MRI scans) to prepare for model training.
- **Model Architecture**: Implements U-Net, a state-of-the-art deep learning model for image segmentation.
- **Performance Metrics**: Evaluates the model using the Dice coefficient and provides an accuracy of 89.6%.
- **Visualization**: Displays segmentation results to visually validate the model's performance.

## Requirements

To run the notebook, ensure you have the following dependencies installed:


- Python 3.x
- TensorFlow
- NumPy
- Matplotlib
- scikit-learn
- pandas

Install the required packages using:

```bash
pip install -r requirements.txt
```

## Usage

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/brain-tumor-segmentation.git
   cd brain-tumor-segmentation
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook:

   ```bash
   jupyter notebook brain-tumor-segmentation-unet-dice-coef-89-6.ipynb
   ```

4. Follow the steps in the notebook to train and evaluate the model.

## Results

The model achieves a Dice coefficient of **89.6%** on the test dataset, demonstrating robust segmentation capabilities for brain tumor images.

### Example Visualization

Include example plots or images from the notebook here, such as:

- Input MRI image
- Ground truth segmentation
- Model prediction