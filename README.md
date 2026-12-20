# Using_VLMs_In_Face_Verification
This MSC project tested the VLMs families Mistral, Qwen and Gemma for their performance in the field of Face Biometrics. 


Attached is a ZIP_File containing the log-files, metrics and scripts used in this MSC project. 
This project were ran using a Linux Environment with 140GB RAM and 20GiB NVIDIA GPU using 13.2 Cuda Toolkit.
This first version of this product is downloadable, but the checkpoints, model-files and python environments used needs to be recreated manually in order to make use of the current version. 

Here is the Zipped research project file: https://drive.google.com/drive/folders/1Opb-7yCbSu_0Y6vydAm6vMTEBuK4V4dL?usp=drive_link
This version will be updated in January 2027 in order to run this project without manual changes.

This is the contents of the README file from the zipped folder:
# FR_LLM and IDPerturb – Research Delivery

## 1. Overview

This package contains a curated collection of source code, research
experiments, configurations, documentation and experimental results
from the FR_LLM and IDPerturb projects.

The package is intended to make the research work accessible to other
researchers while keeping large datasets, pretrained models and
training checkpoints separate.

This is a curated delivery snapshot, not a complete copy of the
original OpenStack environment.

## 2. Project structure

### FR_LLM

Contains research code and experimental material, including:

- Model testing and evaluation scripts.
- Qwen VL fine-tuning experiments.
- Gemma QAT and fine-tuning experiments.
- TGFA research scripts and selected results.
- Configurations, metrics, figures and documentation.

### IDPerturb

Contains:

- IDperturb diffusion implementation and experiments.
- IDiff-Face reference implementation.
- Additional sampling and evaluation scripts.
- Experimental configurations.
- Evaluation results, metrics, figures and contact sheets.

The two nested Git repositories are preserved separately, including
their available Git histories.

## 3. Included content

The delivery includes:

- Python source files and research scripts.
- CUDA and C++ source code where applicable.
- YAML and JSON configurations.
- Markdown documentation and README files.
- Selected CSV and JSON experiment results.
- Figures, plots, PDFs and contact sheets.
- Selected logs and evaluation outputs.
- Both IDPerturb Git repositories and their Git metadata.
- Local research modifications and additional scripts present
  at the time of packaging, subject to the exclusions below.

## 4. Excluded content

The following content is not included in this delivery:

- Archived experiments and backup directories.
- Python and Conda environments.
- Package caches and compiled dependencies.
- Python bytecode and temporary files.
- Large pretrained model files and training checkpoints.
- Large datasets and dataset archives.
- Files larger than 100 MB per file in the initial staging pass.
- The TGFA F1.9-QAT factorial sweep:

  ModelTests/TGFA/runs/adapters/F1.9-QAT/
  sweep_factorial108_tmr01_20261122/

These files remain in the original OpenStack project directories
unless separately archived or removed by the project owner.

Some tracked files are intentionally absent from the curated
Git working trees. Consequently, Git status may report deletions
for excluded files.

## 5. External data and model requirements

The original research environment uses external datasets, model
weights and pretrained models.

Examples include:

- CASIA-WebFace.
- FFHQ-related model weights.
- Pretrained Gemma and Qwen models.
- Fine-tuning checkpoints and trained adapters.
- TGFA token feature arrays and other large intermediate results.

These assets must be obtained separately before running experiments
that depend on them.

Data access and redistribution must comply with the relevant
licenses, permissions and research data-sharing requirements.

## 6. Git repositories

The following independent repositories are included:

### IDperturb
https://github.com/fdbtrs/IDperturb

### IDiff-Face
https://github.com/fdbtrs/IDiff-Face

Their local Git histories and available repository metadata are
preserved. No changes have been pushed to GitHub as part of this
delivery preparation.

## 7. Environment and reproducibility

The original experiments were developed in an OpenStack Linux
environment using Python, PyTorch and GPU-related dependencies.

The original virtual environments and package caches are not
included.

The exact environment requirements, system dependencies, GPU/CUDA
configuration and data paths should be checked before reproducing
experiments on another machine.

Some scripts may still contain machine-specific paths. A separate
path configuration and reproducibility review is recommended before
treating this package as a fully portable software release.


