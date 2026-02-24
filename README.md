---
dataset:
- soil-ai-lab/dummy-soil-dataset
framework:
- torch
- flower
tags:
- federated-learning
- soil-ai
- regression
- cnn
- agriculture
---

# FedLer-Farms

Federated Learning for Soil Property Prediction using 1D CNN models.

This Flower application demonstrates how soil spectral data can be used
to train a multi-target regression model in a federated setting. The
goal is to enable collaborative soil modeling across distributed data
sources without sharing raw data.

The methodology is aligned with:

AI-Driven Soil and Ecosystem Services Monitoring for Everyone\
Soil & Tillage Research (Elsevier)


## Overview

FedLer-Farms trains a 1D Convolutional Neural Network (CNN) for
predicting:

-   Clay_gkg_filtered
-   C_gkg_filtered

Each client trains locally on its partition of soil data. Only model
parameters are shared with the server for aggregation (FedAvg).


## Model Architecture

The global model is a simple 1D CNN designed for spectral/tabular
regression.

### CNN1D

-   Two 1D convolutional layers
-   Optional max pooling
-   Fully connected regression head
-   Multi-output regression

Structure:

-   Conv1D (kernel size configurable)
-   ReLU
-   Conv1D
-   ReLU
-   Flatten
-   Fully connected layer (64 units)
-   Output layer (multi-target)


Output: Multi-target regression vector

The model is implemented in: ```fedler_farms/model.py```

------------------------------------------------------------------------

## Dataset

Dummy dataset hosted on Hugging Face: ```soil-ai-lab/dummy-soil-dataset```.

The dataset contains:

-   Spectral or tabular feature columns
-   Target columns:
    -   Clay_gkg_filtered
    -   C_gkg_filtered

During simulation, the dataset is partitioned across clients.



## Installation

Create a virtual environment:
```bash
python -m venv fedler-env
source fedler-env/bin/activate   
```
Upgrade pip:
```bash
pip install --upgrade pip
```
Install dependencies:
```bash
pip install -e .
```

## Running (Simulation Engine)

Run federated training locally:

    flwr run . local-simulation

This will:

-   Create virtual clients
-   Partition the dataset
-   Train federated CNN
-   Log centralized and distributed metrics

------------------------------------------------------------------------

## Running (Deployment Engine)

1.  Configure a SuperLink in ```\~/.flwr/config.toml```

Example:
```
[superlink.fedler]
options.num-supernodes = 3
options.backend.client-resources.num-cpus = 2
```

2.  Start SuperNodes on each machine
```
flower-supernode --insecure --superlink `<SUPERLINK-ADDRESS>`{=html}
```

3.  Launch federation
```
flwr run . fedler --stream
```

## Configuration

All hyperparameters are defined in pyproject.toml under:

    [tool.flwr.app.config]

Example parameters:

-   num-rounds
-   learning-rate
-   batch-size
-   conv1-filters
-   conv2-filters
-   kernel-size
-   use-pooling


## Metrics

After each round the following are logged:

-   Centralized loss
-   Distributed loss
-   R2 per target
-   RMSE per target
-   RPIQ per target


## Project Structure

fedler_farms/

-   server_app.py
-   client_app.py
-   dataset.py
-   model.py
-   task.py



## Citation

If you use this work, please cite:

AI-Driven Soil and Ecosystem Services Monitoring for Everyone\
Soil & Tillage Research

------------------------------------------------------------------------

Developed under Soil-AI-Lab
