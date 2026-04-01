# 🧠 Graph Neural Network using GraphSAGE (PubMed Dataset)

## 📌 Overview
This project implements a Graph Neural Network (GNN) using the GraphSAGE algorithm to perform node classification on the PubMed citation dataset.

The model learns from both node features and their connections (edges) and uses sampling techniques for efficient training.

---

## 📌 Problem Statement
Graph-structured data is common in real-world applications like social networks and research citation networks. Traditional machine learning models fail to capture relationships between connected data points.

This project aims to:
- Classify nodes in a graph dataset
- Learn from node features and neighboring nodes
- Improve efficiency using node sampling
- Visualize model performance and data distribution

---

## 🚀 Features
- Graph Neural Network using GraphSAGE
- Node classification on PubMed dataset
- Manual node sampling for efficient training
- Training Loss & Accuracy visualization
- Pie Chart and Bar Chart for class distribution
- Clean and simple implementation using PyTorch Geometric

---

## 🛠️ Tech Stack
- Python
- PyTorch
- PyTorch Geometric
- Matplotlib

---

## 📂 Dataset
- PubMed Dataset (Citation Network)
- Provided by PyTorch Geometric

---

## ⚙️ Installation

```bash
pip install torch-geometric matplotlib
