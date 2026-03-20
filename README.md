# Reinforcement Learning-Based Intrusion Detection System (IDS)

## Overview
This project presents a novel approach to network security by developing an **Intrusion Detection System (IDS)** that leverages **Reinforcement Learning (RL)**. By combining **Deep Q-Network (DQN)** and **Q-learning** algorithms, the system provides an adaptive, intelligent solution capable of identifying network anomalies with high precision and minimal human intervention.

This project was developed as a Bachelor of Science (B.Sc) thesis in Computer Science at the University of Ilorin.

## Key Features
*   **Hybrid RL Architecture:** Integrates the function approximation capabilities of DQN with the stability of tabular Q-learning to create a robust detection agent.
*   **Feature Engineering:** Utilizes **Mutual Information (MI) scores** for dimensionality reduction, eliminating redundant features and improving computational efficiency.
*   **High Performance:** Achieved an accuracy of **99.27%** on the CIC-IDS2017 dataset.
*   **Real-time Potential:** Designed to minimize false positives (0.96%) and false negatives (0.18%), addressing "alert fatigue" in security operations.

## Performance Metrics
The model was evaluated using the CIC-IDS2017 dataset (specifically the *Friday-WorkingHours-Afternoon-PortScan* subset).

| Metric | Class 0 (Benign) | Class 1 (Malicious) |
| :--- | :--- | :--- |
| **Accuracy** | 99.27% | 99.27% |
| **Precision** | 99.77% | 99.24% |
| **Recall** | 99.04% | 99.82% |
| **F1-Score** | 99.40% | 99.53% |
| **AUC-ROC** | 0.99 | 0.99 |

## Technology Stack
*   **Language:** Python 3.x
*   **Core Frameworks:** TensorFlow, Keras
*   **Data Processing:** NumPy, Pandas, Scikit-learn
*   **Visualization:** Matplotlib, Seaborn
*   **Environment:** Google Colab, Jupyter Notebook

## Project Structure
*   `Balikis_RL_IDS_.ipynb`: The primary Jupyter notebook containing the implementation, data preprocessing, feature selection, and model training.
*   `data/`: (If applicable) Directory for dataset files.
*   `docs/`: Contains the full project report (PDF/DOCX).

## Methodology
1.  **Data Acquisition:** Used the CIC-IDS2017 dataset to simulate network traffic.
2.  **Preprocessing:** Cleaned data by removing noise, handling NaNs/INFs, and normalizing values to a [0, 1] range.
3.  **Feature Selection:** Applied Mutual Information (MI) scores to rank and select the most relevant features.
4.  **Model Building:** Implemented a custom `HybridAgent` class combining DQN and Q-learning.
5.  **Training:** Utilized an epsilon-greedy strategy for exploration and experience replay for efficient learning.
6.  **Evaluation:** Validated performance using Confusion Matrix, Classification Report, and ROC-AUC curves.

## How to Run
1. Clone this repository.
2. Ensure you have the required libraries installed:
   ```bash
   pip install tensorflow numpy pandas scikit-learn matplotlib seaborn
   
