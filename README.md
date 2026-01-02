# Formula 1 Pit-Stop Intent Classification

This project implements a binary natural language processing (NLP) classifier to identify pit-stop intent in Formula 1 team radio communications. The model classifies each radio message as either **pit_intent** or **not_pit** based on its semantic content.

## Repository Contents

- `binary_classifier.ipynb`  
  Main Jupyter notebook containing data extraction, preprocessing, model training, evaluation, and analysis.

- `requirements.txt`  
  List of all Python package dependencies required to run the notebook.

- `data/input/all_messages.csv`  
  CSV file containing over 26,000 Formula 1 radio messages from the 2025 season. Each row includes the message timestamp, text content, and binary label indicating pit-stop intent.

- `model_full.pth`  
  Pretrained PyTorch model checkpoint. This file can be loaded to bypass the training step and directly run evaluation or inference.


## Setup

It is recommended to use a virtual environment. Install all dependencies with:

```bash
pip install -r requirements.txt
```

## Running the Project

Launch the Jupyter notebook:

```bash
jupyter notebook uda_final_project.ipynb
```

Execute the notebook cells sequentially to reproduce the full workflow, including training, validation, threshold selection, and final test evaluation.

## Hardware Requirements

All model training was performed using the following hardware:

- **GPU:** NVIDIA GeForce RTX 3070 Ti Laptop GPU  
- **Training time:** Approximately 10 minutes per epoch

Training on CPU is possible but not recommended due to significantly longer runtimes.
