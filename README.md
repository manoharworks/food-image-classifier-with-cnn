# Food Image Classifier

A PyTorch convolutional neural network (CNN) and Streamlit interface for classifying food images into four categories:

- Donuts
- French Fries
- Fried Rice
- Samosa

## Project layout

```text
.
├── Image Classifier.py  # Streamlit application
├── model.py             # CustomCNN architecture
├── trainNN.py           # Training and evaluation helpers
├── customCNN.ipynb      # Training exploration notebook
├── CustomDataSet/data/  # Local train/test image folders (not committed)
└── models/              # Saved model weights (not committed)
```

## Setup

This project uses Python 3.12. Create and activate the included virtual environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run the web app

The interface expects trained weights at `models/modelv0.pth`.

```bash
streamlit run "Image Classifier.py"
```

Then open the local URL shown by Streamlit and upload a JPG or PNG image.

## Data and model files

The training data should use the following folder structure:

```text
CustomDataSet/data/
├── train/
│   ├── donuts/
│   ├── french_fries/
│   ├── fried_rice/
│   └── samosa/
└── test/
    ├── donuts/
    ├── french_fries/
    ├── fried_rice/
    └── samosa/
```

Datasets and model checkpoints are deliberately excluded from Git because they can be large. Keep them locally or publish them through a suitable data/model hosting service.

## Training

Use `customCNN.ipynb` to prepare image transforms and data loaders, create `CustomCNN` from `model.py`, and call `trainNN.train(...)`. Save the trained state dictionary to `models/modelv0.pth` before launching the app.

## Notes

The model expects RGB images resized to 128 × 128 pixels. The class order used by the app is Donuts, French Fries, Fried Rice, and Samosa.
