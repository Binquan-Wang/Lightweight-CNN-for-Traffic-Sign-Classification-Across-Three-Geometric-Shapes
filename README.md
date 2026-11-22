# Traffic Sign Classification Using a Lightweight CNN

## 1. Project Overview

This project uses a lightweight convolutional neural network (CNN) to classify traffic signs of three different shapes. This project also investigated how the size of the dataset and the batch size affect the training time and model performance. The aim is to understand how the model handles datasets that are 1,000 times larger.

## 2. Dataset

The project uses the German Traffic Sign Recognition Benchmark (GTSRB).

Three traffic sign categories were selected:

- Priority Road (Class 12) – Diamond
- No Entry (Class 17) – Circle
- Children Crossing (Class 28) – Triangle

The dataset was divided into:

| Dataset | Number of Images |
|---|---:|
| Training | 2,040 |
| Validation | 480 |
| Testing | 1,200 |

Images were resized to 32 × 32 pixels before training.

## 3. Tools and Libraries

The project was developed using Python and Jupyter Notebook in Visual Studio Code.

Main libraries:

- PyTorch
- torchvision
- NumPy
- pandas
- Matplotlib
- scikit-learn
- Pillow

## 4. How to Run the Project

First, install the required Python libraries:

`pip install torch torchvision numpy pandas matplotlib scikit-learn pillow`

Open the project in VS Code and select a Python environment with these libraries installed.

Run the notebooks in the following order:

| File | Description |
|---|---|
| 1. introduction.md | Introduction and research question |
| 2.Data_Exploration.ipynb | Data exploration and preprocessing |
| 3.CNN_Model.ipynb | CNN model training |
| 4.Model_Evaluation.ipynb | Model evaluation |
| 5.Scalability_Analysis.ipynb | Scalability experiments |
| 6.conclusion.ipynb | Discussion and conclusion |
| reference.md | References |

Start with the Data Exploration notebook to download the GTSRB dataset and create the training and validation split. The later notebooks use the saved data and model files.

The notebooks are designed to run with the working directory set to `report/`.

## 5. Model Results

The CNN was trained for five epochs.

The final test results were:

| Metric | Result |
|---|---:|
| Accuracy | 95.08% |
| Macro Precision | 91.70% |
| Macro Recall | 93.43% |
| Macro F1-score | 92.33% |

The model performed well overall, although some traffic signs were more difficult to classify than others.

## 6. Scalability Analysis

The project compared different training dataset sizes and batch sizes.

Training time increased with dataset size. Larger batch sizes reduced training time in the experiments.

If the training dataset increased by 1,000 times, it would contain 2,040,000 images. GPU acceleration, mini-batch training and more efficient data loading could help process larger datasets.

## 7. Project Structure

The `report/` folder contains the notebooks and written report sections.

- `data/` – Downloaded dataset
- `figures/` – Generated figures
- `outputs/` – Saved model and experiment results

## 8. Author

Binquan Wang

## 9. References

The dataset and technical references are listed in `report/reference.md`.
