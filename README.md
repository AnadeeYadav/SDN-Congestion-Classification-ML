# SDN Congestion Classification Using Machine Learning

## Overview

This project investigates the application of Machine Learning techniques for congestion classification in Software-Defined Networking (SDN) environments.

A simulated SDN topology is developed using Mininet, where network traffic is generated under different offered-load conditions. Network performance measurements are collected and used to construct a dataset for supervised Machine Learning.

Four Machine Learning approaches are implemented and evaluated:

- Random Forest
- Support Vector Machine (SVM)
- XGBoost
- Long Short-Term Memory (LSTM)

The project also investigates model generalization and feature importance to understand classification performance under varying network traffic conditions.

## Objectives

- Develop a software-defined network simulation using Mininet.
- Generate network traffic under different offered-load conditions.
- Collect network performance measurements.
- Develop a dataset for congestion classification.
- Compare multiple Machine Learning models.
- Evaluate model performance using classification metrics.
- Investigate model generalization using Leave-One-Group-Out cross-validation.
- Analyze feature contributions using feature importance and permutation importance.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Network Simulation | Mininet |
| SDN Switching | Open vSwitch |
| SDN Controller Framework | OS-Ken |
| Traffic Generation | iperf |
| Data Processing | NumPy, Pandas |
| Machine Learning | Scikit-learn, XGBoost |
| Deep Learning | TensorFlow, Keras |
| Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Operating Environment | Ubuntu VM and Windows |

## SDN Network Topology

The network is implemented using Mininet with:

- 4 OpenFlow switches
- 2 end hosts
- Interconnected switches arranged in a diamond topology
- 10 Mbps inter-switch link bandwidth
- 5 ms inter-switch link delay

The topology provides multiple paths between the hosts and enables traffic experiments under different offered-load conditions.

### Network Topology

```text
                  s2
                /    \
        h1 --- s1      s4 --- h2
                \    /
                  s3
```

The topology is used to generate traffic and collect network performance measurements.

## Dataset Description

The dataset is generated through UDP traffic experiments in the Mininet environment.

A total of 80 experiments are performed using eight offered traffic-load levels, with ten repetitions per level.

### Traffic Load Levels

| Offered Load (Mbps) | Repetitions |
|---:|---:|
| 1 | 10 |
| 3 | 10 |
| 5 | 10 |
| 8 | 10 |
| 10 | 10 |
| 12 | 10 |
| 15 | 10 |
| 20 | 10 |

### Dataset Features

| Feature | Description |
|---|---|
| offered_load_mbps | Configured offered traffic load |
| throughput_mbps | Measured network throughput |
| jitter_ms | Measured packet delay variation |
| packets_lost | Number of lost packets |
| packets_total | Total number of transmitted packets |
| packet_loss_percent | Percentage of packets lost |
| link_utilization_percent | Estimated link utilization |
| congestion_label | Binary congestion classification |
| repetition | Experiment repetition identifier |

### Target Variable

The target variable is `congestion_label`.

- `0` – No Congestion
- `1` – Congestion

**Note:** Congestion labels are generated using predefined packet-loss and jitter conditions. Therefore, the classification models learn to reproduce the implemented labeling criteria.

## Machine Learning Models

Four approaches are implemented and compared.

### 1. Random Forest

An ensemble learning algorithm that combines multiple decision trees to perform binary congestion classification.

### 2. Support Vector Machine

An SVM classifier with an RBF kernel is used to identify decision boundaries between congested and non-congested network conditions.

### 3. XGBoost

A gradient-boosting algorithm that builds decision trees sequentially to improve classification performance.

### 4. Long Short-Term Memory

An LSTM-based neural network is implemented as an exploratory deep-learning baseline.

In this implementation, the selected input features are reshaped into a sequence-like representation. They are not actual time-series sequences.

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

These metrics provide insight into the models' ability to identify congestion conditions.

## Generalization Testing

To investigate performance under unseen traffic-load conditions, Leave-One-Group-Out cross-validation is implemented.

The offered traffic load is used as the grouping variable.

In each iteration, one traffic-load group is excluded from training and used for testing.

This provides a more challenging evaluation than a conventional random train-test split because the model is evaluated on an offered-load level not included in its corresponding training fold.

## Model Explainability

Feature importance analysis is performed using Random Forest and XGBoost.

Two techniques are investigated:

1. Built-in feature importance.
2. Permutation feature importance.

The selected input features are:

- Offered Load
- Throughput
- Link Utilization

Correlation analysis is also performed to investigate relationships between the selected network parameters.

## Project Structure

```text
SDN/
│
├── sdn_traffic_dataset.csv
├── requirements.txt
├── README.md
│
└── notebooks/
    │
    ├── 01_EDA_and_Preprocessing.ipynb
    ├── 02_ML_Model_Development.ipynb
    ├── 03_Model_Comparison_and_Analysis.ipynb
    ├── 04_Generalization_Testing_and_Validation.ipynb
    ├── 05_Model_Explainability_and_Feature_Importance.ipynb
    ├── 06_Final_Results_and_Project_Conclusion.ipynb
    │
    ├── trained_models/
    │   ├── random_forest.pkl
    │   ├── xgboost.pkl
    │   ├── svm.pkl
    │   └── lstm_model.keras
    │
    ├── processed_data/
    │
    └── results/
        ├── model_comparison.csv
        ├── final_model_comparison.csv
        ├── final_model_ranking.csv
        ├── random_forest_feature_importance.csv
        ├── xgboost_feature_importance.csv
        ├── random_forest_permutation_importance.csv
        ├── xgboost_permutation_importance.csv
        └── [Generated graphs and additional results]
```

*The structure above describes the intended repository organization. Include only files that actually exist in your repository.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

Replace the repository URL with your actual GitHub repository URL.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Activate it on Ubuntu:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks inside the `notebooks` directory.

### 5. Execute the Notebooks

Run the notebooks in the following order:

1. `01_EDA_and_Preprocessing.ipynb` – Exploratory Data Analysis and preprocessing.
2. `02_ML_Model_Development.ipynb` – Machine Learning model development.
3. `03_Model_Comparison_and_Analysis.ipynb` – Model comparison and performance analysis.
4. `04_Generalization_Testing_and_Validation.ipynb` – Generalization testing.
5. `05_Model_Explainability_and_Feature_Importance.ipynb` – Model explainability.
6. `06_Final_Results_and_Project_Conclusion.ipynb` – Final results and conclusions.

The notebooks should be executed sequentially because later stages depend on files generated by earlier stages.

## Results

The initial random train-test split produced the following results:

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 1.0000 | 1.00 | 1.00 | 1.0000 | 1.0000 |
| SVM | 1.0000 | 1.00 | 1.00 | 1.0000 | 1.0000 |
| XGBoost | 0.9375 | 0.90 | 1.00 | 0.9474 | 1.0000 |
| LSTM | 0.8125 | 0.75 | 1.00 | 0.8571 | 0.8889 |

These are the initial random-split results, not the generalization-testing results.

Further evaluation is conducted using Leave-One-Group-Out cross-validation to investigate performance on unseen traffic-load groups.

## Key Findings

- Random Forest and SVM achieved perfect classification scores under the initial random train-test split.
- XGBoost also demonstrated strong classification performance.
- LSTM was evaluated as an exploratory deep-learning baseline.
- Generalization testing provides a more challenging assessment of model performance.
- Feature importance analysis helps identify the network measurements contributing to congestion classification.
- Throughput and link utilization may have overlapping importance because the latter is estimated using throughput relative to link capacity.

## Limitations

- The dataset contains only 80 experiments.
- Congestion labels are generated using predefined rules rather than independently measured ground truth.
- The experiments use a limited simulated network topology.
- Only selected traffic-load conditions are evaluated.
- Throughput and link utilization are correlated.
- The LSTM implementation does not use genuine temporal sequences.
- The project focuses on congestion classification and does not implement automated traffic rerouting or a complete production SDN control system.

## Future Scope

Potential extensions include:

- Collecting larger datasets under more diverse network conditions.
- Testing additional SDN topologies.
- Developing genuine time-series congestion prediction models.
- Integrating real-time traffic monitoring.
- Deploying the classification model within an SDN controller.
- Implementing intelligent congestion mitigation and dynamic traffic rerouting.
- Exploring reinforcement learning for adaptive network resource management.

## Conclusion

This project demonstrates the application of Machine Learning techniques to congestion classification in Software-Defined Networking environments.

A Mininet-based network simulation was used to generate traffic measurements, which were subsequently analyzed using Random Forest, SVM, XGBoost, and LSTM models.

Model comparison, generalization testing, and feature importance analysis were performed to evaluate classification performance and understand the influence of network traffic parameters.

The results provide a foundation for further development of intelligent SDN monitoring systems and future research into predictive congestion management.

## Author

**Anadee Yadav**

Electronics and Telecommunication Engineering

RV College of Engineering, Bangalore

