# Team YellowSubmarine – Project Context and Technical Summary

## Overview

This presentation documents the work carried out by **Team YellowSubmarine** for an NYU machine learning/computer vision project focused on **Self-Supervised Learning (SSL)** using Vision Transformers.

The team's objective was to train a robust visual representation model without relying on labeled data and evaluate its performance across multiple benchmark datasets.

---

# Project Motivation

Self-supervised learning has become an important direction in computer vision because it allows models to learn useful image representations without requiring expensive manual annotation.

The project explored modern SSL approaches and attempted to build a competitive solution under realistic computational constraints.

---

# Initial Approach: DINOv2

The team initially experimented with **DINOv2**.

## Why DINOv2?

DINOv2 combines ideas from:

- DINO
- iBOT
- Vision Transformers
- Self-distillation

It is one of the strongest modern SSL frameworks.

## Challenges Encountered

The approach was eventually abandoned because:

- Computational cost was too high.
- Repository complexity made experimentation difficult.
- Hyperparameter tuning for available hardware was challenging.
- Training repeatedly collapsed.
- Evaluation overhead was impractical.

This led the team to investigate an alternative approach.

---

# Final Model: iBOT

The project ultimately adopted **iBOT**.

## Core Ideas

iBOT introduces:

### 1. Self-Distillation

A teacher network guides a student network during training.

### 2. Masked Patch Prediction

Parts of the image are hidden, and the model learns to reconstruct their representations.

### 3. Dual-Loss Training

Multiple objectives improve feature quality.

### 4. Cross-View Consistency

Different augmentations of the same image should produce consistent embeddings.

---

# Model Configuration

## Backbone

- Vision Transformer Small (ViT-S)
- Approximately 22 million parameters

## Training Hyperparameters

### Architecture

- Patch size: 8

### Optimization

- Batch size: 192
- Learning rate: 0.0005
- Optimizer: AdamW
- Weight decay: 0.04
- Gradient clipping: 3.0

### Multi-Crop Strategy

Global crops:
- Count: 2
- Scale: [0.4, 1.0]

Local crops:
- Count: 6
- Scale: [0.05, 0.4]

### Teacher Network

- Momentum teacher: 0.996
- Teacher temperature: 0.04

### Warmup

- 20 warmup epochs

---

# Computational Resources

Training was performed using NYU Abu Dhabi HPC resources.

## Hardware

- Two NVIDIA A100 GPUs

## Training Statistics

- Approximately 10 minutes per epoch
- Total epochs: 590
- Total training time: roughly 100 hours

This reflects a substantial computational investment while remaining practical for an academic project.

---

# Training Evaluation

Model quality was monitored using:

## k-NN Evaluation

- k = 20 nearest neighbors
- Performed on Dataset 2 (ImageNet variant)

## Observations

- Validation accuracy steadily improved.
- Performance plateaued around epoch 530.
- Final submission used the checkpoint from approximately epoch 570.

The final k-NN@20 accuracy reached approximately:

**0.625**

---

# Linear Probing

After SSL pretraining, representations were evaluated using linear classifiers.

Separate hyperparameters were selected for each dataset.

## Dataset 1

- Batch size: 16
- Learning rate: 0.005
- Weight decay: 1e-5

## Dataset 2

- Batch size: 512
- Learning rate: 0.02
- Weight decay: 1e-5

## Dataset 3

- Batch size: 128
- Learning rate: 0.01
- Weight decay: 1e-5

Grid search was used to determine these settings.

---

# Final Results

The outcomes varied significantly across datasets.

## Dataset 2

Excellent performance.

The team achieved one of the top leaderboard positions.

---

## Dataset 3

Strong performance.

Again, the model ranked competitively.

---

## Dataset 1

Performance was significantly weaker.

The presentation humorously characterizes:

- Dataset 2 and 3:
  "Performed amazingly."

- Dataset 1:
  "A disaster."

This suggests that the learned representations generalized well for some domains but struggled on Dataset 1.

---

# Lessons Learned

Several opportunities for improvement were identified.

## Additional Training Data

Especially for bird-related images.

Potential strategies:

- Retrain from scratch.
- Continue training using combined datasets.

---

## Better Feature Utilization

Incorporate:

- Multi-scale features.
- Intermediate feature representations.

---

## Borrow Ideas from DINOv2

Although DINOv2 was abandoned initially, some of its architectural improvements could potentially strengthen the iBOT pipeline.

---

# Technical Takeaways

This project demonstrates several important concepts in modern self-supervised learning:

## Self-Supervised Representation Learning

Learning useful features without labels.

## Vision Transformers

Using transformer architectures for image understanding.

## Teacher-Student Distillation

Training a student model from a momentum-updated teacher.

## Masked Image Modeling

Predicting hidden image regions.

## Multi-Crop Augmentation

Learning invariance across image scales.

## Linear Probing

Evaluating representation quality using simple classifiers.

## k-NN Evaluation

Monitoring SSL performance without expensive end-to-end fine-tuning.

---

# Project Narrative

The overall story of the project is:

1. Attempt an ambitious DINOv2 implementation.
2. Encounter computational and optimization difficulties.
3. Pivot to iBOT.
4. Carefully tune training hyperparameters.
5. Train for nearly 600 epochs on A100 GPUs.
6. Achieve strong results on two benchmark datasets.
7. Identify weaknesses on one dataset.
8. Analyze future improvements and potential research directions.

---

# AI Context Summary

If another AI system needs context for this project, the essential points are:

- Academic NYU SSL computer vision project.
- Initial attempt with DINOv2 failed due to complexity and compute requirements.
- Final solution based on iBOT.
- ViT-S backbone (22M parameters).
- Teacher-student self-distillation with masked patch prediction.
- Multi-crop training.
- 590 training epochs.
- Trained on 2× A100 GPUs.
- ~100 hours of total compute.
- k-NN evaluation peaked around 0.625.
- Strong leaderboard performance on Datasets 2 and 3.
- Poor performance on Dataset 1.
- Future work includes additional data, multi-scale features, and DINOv2-inspired improvements.
