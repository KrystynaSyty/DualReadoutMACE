# Dual Readout MACE

This repository implements a **Dual Readout MACE** model, a machine learning framework for Molecular Dynamics (MD) that fine-tunes a pre-trained MACE potential.

## Project Overview

The core idea is to use a pre-trained MACE model as a feature extractor and add a trainable readout head to predict energy corrections ("delta energy").

### Key Components:
- **Base Model**: A pre-trained MACE model (frozen during training).
- **Dual Readout Head**:
    - **PCA Layer**: Reduces the dimensionality of MACE features (optional, unsupervised).
    - **MLP**: A Multi-Layer Perceptron (SiLU or SwiGLU activation) that predicts energy corrections from the features.
- **Shift Handling**: Supports atomic and molecular energy shifts to baseline the predictions.

### Directory Structure:
- `src/`: Source code for the model and utilities.
    - `models/`: Contains the `DualReadoutMACE` class and `PCALayer`.
    - `train/`: Training loop and data loading utilities.
- `templates/`: Various scripts for data generation and training.
- `tests/`: Jupyter notebooks for testing and validation (in Polish/English).
- `training.py`: Main script to train the model.

## Getting Started

### Prerequisites
- Python 3.8+
- PyTorch
- MACE (https://github.com/ACEsuit/mace)
- ASE (Atomic Simulation Environment)
- PyTorch Geometric (PyG)

### Training
To train the model, run:

```bash
python training.py
```

*Note: Ensure you have the necessary datasets (`.xyz` files) and pre-trained model paths configured in `training.py`.*

---

# How to use Jules in your GitHub

**Jules** is your AI Software Engineer companion, capable of helping you develop, maintain, and understand this codebase.

## What Jules Can Do
Jules acts like a skilled developer on your team. You can ask Jules to:
1.  **Write Code**: "Implement a new loss function in `src/train/train.py`."
2.  **Refactor**: "Clean up `training.py` and move configuration to a separate file."
3.  **Debug**: "Why is the validation loss diverging?"
4.  **Write Tests**: "Add unit tests for the `PCALayer` in `src/models/`."
5.  **Explain Code**: "Explain how `DualReadoutMACE` handles atomic shifts."

## How to Interact
You can interact with Jules directly through the interface where you found this repository.

### Workflow
1.  **Assign a Task**: Tell Jules what you want to achieve. Be as specific as possible.
    *   *Good*: "Create a script to plot the training loss history from the log file."
    *   *Vague*: "Fix the code."
2.  **Review the Plan**: Jules will propose a plan. Review it to ensure it matches your expectations.
3.  **Execution**: Jules will write code, run commands, and verify changes.
4.  **Review Changes**: Jules will present the changes. You can ask for modifications or approve them.

### Tips for Best Results
- **Context is King**: If referring to a specific file or function, name it.
- **Iterate**: If the result isn't perfect, give feedback. Jules will adjust.
- **Ask Questions**: Jules understands the codebase and can answer questions about architecture or dependencies.

## Example Interaction

> **User**: "Jules, I want to add a dropout layer to the MLP in `models.py` to prevent overfitting."
>
> **Jules**: "I can help with that. I will modify `MLPReadout` to accept a `dropout` parameter and apply it in the forward pass. Shall I proceed?"
>
> **User**: "Yes, please."
>
> *(Jules implements the change and runs tests)*
