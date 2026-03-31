# LeafDoc: AI-Powered Crop Disease Detection

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.10+-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A deep learning system that identifies plant diseases from leaf photographs using Convolutional Neural Networks.

![Demo](outputs/plots/prediction_result.png)

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Dataset](#dataset)
- [Model Architecture](#model-architecture)
- [Results](#results)
- [Project Structure](#project-structure)
- [Future Work](#future-work)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

LeafDoc helps farmers diagnose crop diseases by analyzing photos of plant leaves. Simply take a picture of a leaf, and the model predicts whether the plant is healthy or diseased—and if diseased, identifies the specific condition.

**Supported crops:** Tomato, Potato, Bell Pepper  
**Detectable conditions:** 10 classes (healthy + various diseases)

---

## Features

- **Accurate Detection** — 91%+ validation accuracy
- **Easy to Use** — Just provide an image path
- **Fast Inference** — Predictions in under 1 second
- **Confidence Scores** — Know how certain the model is
- **Extensible** — Easy to add new crops and diseases

---

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Steps

```bash
# Clone the repository
git clone [github.com](https://github.com/yourusername/leafdoc.git)
cd leafdoc

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
