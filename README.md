# Liver Cirrhosis Detection with Classical Machine Learning

Detects liver cirrhosis from medical images using hand-crafted image features and classical ML classifiers.

## What's inside

- `ImgPrj (1).ipynb`: preprocessing, feature extraction, model training and evaluation

## Approach

- **Image processing:** denoising (total variation, Wiener, Richardson-Lucy), flood-fill segmentation
- **Features:** Local Binary Patterns (texture)
- **Models:** SVM, Random Forest, Gradient Boosting, KNN, Gaussian Naive Bayes, tuned with GridSearchCV

## Results

Best model: **Random Forest with about 89% accuracy** on a small 37-image test set, so treat this as a proof of concept.

## Tech stack

Python, scikit-learn, scikit-image, OpenCV, NumPy, Matplotlib

## Run

Open the notebook in Google Colab, mount your Drive with the dataset, and run all cells.

## Related

Deep learning version: [liver-cirrhosis-detectionDL-](https://github.com/ShadenEssam/liver-cirrhosis-detectionDL-)

## Author

Shaden Essam
