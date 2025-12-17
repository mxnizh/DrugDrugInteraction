# Explainable Drug–Drug Interaction Prediction using Graph Neural Networks

## Overview
This project aims to predict potential drug–drug interactions (DDIs) using
Graph Neural Networks (GNNs) by modeling drug molecules as graphs of atoms and bonds.
The system also provides explainability by highlighting molecular substructures
that influence interaction predictions.

## Motivation
Adverse drug–drug interactions are a major concern in healthcare and can lead to
serious side effects or reduced drug efficacy. Early prediction of DDIs can support
safer medication practices and clinical decision-making.

## High-Level Pipeline
1. Drug molecular data (SMILES strings)
2. Molecular graph construction using RDKit
3. Graph Neural Network (GCN / GAT) for representation learning
4. Pairwise drug interaction prediction
5. Explainability using attention mechanisms

## Tech Stack
- Python
- PyTorch & PyTorch Geometric
- RDKit
- Git & GitHub

## Status
🚧 Prototype under active development (Target: working demo by Jan 6)
