# Filtering and Classification of ICBHI Lung Sounds

Colab notebooks and the official split file for ICBHI 2017 lung sound experiments, centered on wavelet denoising (Universal and adaptive BayesShrink) and classical filtering (FIR, IIR, NLMS) evaluated across lightweight classifiers (SVM, XGBoost, Random Forest, MLP), a log-mel CNN, and AudioSet-pretrained MobileNets (mn04_as, mn10_as).

## Files
- `01_synthetic_wavelet_benchmark.ipynb`: Synthetic signal denoising benchmark (Table 1)
- `02_icbhi_wavelet_benchmark.ipynb`: ICBHI wavelet denoising with added noise (Table 2)
- `03_icbhi_svm_classification.ipynb`: Wavelet SVM and cost (Table 3)
- `04_icbhi_logmel_cnn_classification.ipynb`: Log-mel CNN vs. SVM (Table 4)
- `04_icbhi_preprocessing_classifiers_benchmark.ipynb`: 16 preprocessing × classifier combinations (Table 5)
- `05_icbhi_pretrained_mobilenet_cv.ipynb`: EfficientAT 5-fold patient-wise CV (Table 6)
- `06_icbhi_mn04_test_evaluation.ipynb`: `mn04_as` test set evaluation (Table 7)
- `7_icbhi_svm_noise_robustness_cv.ipynb`: SVM noise robustness CV (Table 8)
- `ICBHI_challenge_train_test.txt`: Official train/test split list

## Setup
1. Place the ICBHI 2017 audio archive
2. Install the required Python packages for your Colab/local environment.
3. Enable GPU in Colab for notebooks `05`, `06`, and `07` / `04` as needed.

## Notes
- Official split includes 2 overlapping patients (`156`, `218`); test-set notes and shared-patient checks are documented in the notebooks.
- Recording `226_1b1_Pl_sc_Meditron` is mapped to `226_1b1_Pl_sc_LittC2SE`.
