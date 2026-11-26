# Traffic Sign Classification Using a Lightweight CNN

## 1. Project Overview

This project investigates traffic sign classification using a lightweight Convolutional Neural Network (CNN).

The aim is to evaluate the model's classification performance and examine how dataset size and batch size affect computational efficiency. The project also considers how the approach could be scaled to handle 1,000 times more data.

## 2. Project Group and Contributions

**Project Type:** Individual project

**Student:** Binquan Wang

**Equity:** 100% (solo project)

This assessment was completed individually with the tutor's permission.

I was responsible for the project design, dataset preparation, exploratory data analysis, CNN implementation, model evaluation, scalability experiments and project documentation.

The notebooks and GitHub repository provide evidence of the work completed.

## 3. Dataset

The project uses the German Traffic Sign Recognition Benchmark (GTSRB).

Three categories were selected:

| Class ID | Traffic Sign | Shape |
|---|---|---|
| 12 | Priority Road | Diamond |
| 17 | No Entry | Circle |
| 28 | Children Crossing | Triangle |

The dataset was divided into:

| Dataset | Images |
|---|---:|
| Training | 2,040 |
| Validation | 480 |
| Test | 1,200 |

All images were resized to 32 × 32 pixels before training.

## 4. Preparation and Environment
### Development Environment

The project was developed in Visual Studio Code using Jupyter Notebook on macOS.

The following software and hardware environment was used:

| Component | Version / Configuration |
|---|---|
| Python | 3.12.7 |
| PyTorch | 2.5.0 |
| torchvision | 0.29.2 |
| Operating System | macOS 15.7.7 |
| Computing Device | Apple MPS (GPU acceleration) |

Apple MPS was used to accelerate CNN training. The dataset was stored in `report/data/gtsrb/`, and all experiments were run locally on my Mac.
### Software

The project was developed using Python and Jupyter Notebook in Visual Studio Code on macOS.

The development environment used Python 3.12.7.

Main Python libraries:

- PyTorch and torchvision
- NumPy
- pandas
- Matplotlib
- scikit-learn
- Pillow

Install the required libraries using:

```bash
python -m pip install torch torchvision numpy pandas matplotlib scikit-learn pillow jupyter
```

### Hardware

The notebooks automatically select an available computing device: CUDA, Apple MPS or CPU.

The exact device and library versions should be checked from the notebook outputs when reproducing the experiments.

### Dataset Preparation

The dataset is stored in:

`report/data/gtsrb/`

Large dataset files are managed using Git LFS. After cloning the repository, run:

```bash
git lfs install
git lfs pull
```

The Data Exploration notebook can also download the original GTSRB dataset using torchvision when required.

### Expected Running Time

The latest five-epoch CNN training experiment took approximately 3.09 seconds on the development machine, excluding the initial data preparation and validation time. Running all notebooks, including the repeated scalability experiments, takes longer. Actual execution time depends on the hardware and whether the dataset has already been downloaded.

## 5. How to Run the Project

Open the project in VS Code and select a Python environment containing the required packages. Set the notebook working directory to `report/`.

Run the files in the following order:

| File | Description |
|---|---|
| 1.introduction.md | Project background and research question |
| 2.Data_Exploration.ipynb | Data preparation and EDA |
| 3.CNN_Model.ipynb | CNN architecture and training |
| 4.Model_Evaluation.ipynb | Test evaluation and error analysis |
| 5.Scalability_Analysis.ipynb | Dataset size and batch size experiments |
| 6.conclusion.ipynb | Discussion and conclusion |
| 7.reference.md | References |

Section 2 creates the training and validation split. Section 3 uses this split and saves the trained CNN. Section 4 loads the saved model for evaluation.

For this reason, the notebooks should be run in the stated order.

## 6. Model Results

The CNN was trained for five epochs.

The independent test results were:

| Metric | Result |
|---|---:|
| Accuracy | 95.08% |
| Macro Precision | 91.70% |
| Macro Recall | 93.43% |
| Macro F1-score | 92.33% |

The CNN performed well overall, although classification performance varied between the three traffic sign categories The majority-class baseline achieved 57.50% accuracy and 24.34% Macro F1-score, compared with 95.08% accuracy and 92.33% Macro F1-score for the CNN. Bootstrap analysis using 2,000 resamples gave a 95% confidence interval of 93.83%–96.33% for accuracy and 90.42%–94.26% for Macro F1-score.


## 7. Scalability Analysis

The project compared different training dataset sizes and batch sizes. The experiments showed that the training time per epoch generally increased with dataset size. Larger batch sizes reduced training time in the measured experiments. If the training dataset increased by 1,000 times, it would contain approximately 2.04 million images. The scalability analysis discusses data storage, computational requirements, GPU acceleration and more efficient data loading. A linear regression fitted to the measured dataset sizes achieved an R² of 0.9990. For a dataset containing 2.04 million training images, the estimated training time was 33.41 minutes for five epochs on the same device. Estimated image storage was 6.27 GB using uint8 or 25.07 GB using float32. These estimates are theoretical extrapolations and may not reflect actual performance at this scale.


## 8. Project Structure

- `report/data/`: GTSRB dataset
- `report/figures/`: Generated figures
- `report/outputs/`: Model outputs and experiment results
- `report/*.ipynb`: Data analysis and machine learning experiments

## 9. References

The references used in this project are listed in `report/7.reference.md`.