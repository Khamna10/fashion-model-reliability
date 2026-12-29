# Fashion Model Reliability

A small study of how three simple models behave on clothing images when the images get noisy.

## What I did
- Dataset: Fashion-MNIST (10,000-image subset)
- Models: Logistic Regression, Random Forest, Neural Net (MLP)
- Noise levels added to test images: 0.0, 0.1, 0.2, 0.3
- Measures: accuracy and calibration error (ECE)
- 3 random seeds per model

## Results
<img width="1089" height="390" alt="image" src="https://github.com/user-attachments/assets/18256c08-6419-4e33-850f-f886ea700906" />


- On clean images the three models were within about 2 percentage points, with the Neural Net slightly ahead.
- As noise increased, Logistic Regression degraded the least and Random Forest the most.
- The Neural Net was best calibrated on clean data but worst at the highest noise level.

## Limitations
- Small subset, 3 seeds, simple models, one dataset.
- Differences between models are indicative, not conclusive.

## How to run
Open the notebook in Google Colab and run all cells.
