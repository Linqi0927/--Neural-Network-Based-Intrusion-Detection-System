# 基于神经网络的入侵检测系统-Neural-Network-Based-Intrusion-Detection-System
本项目是Python 程序设计课程的课程实践任务，基于 NSL‑KDD 数据集实现5 分类网络入侵检测（正常、DoS、Probe、R2L、U2R）。项目采用模块化设计，使用多层感知机（MLP）完成数据预处理、模型构建、训练、评估与可视化全流程，用于巩固 Python 编程、深度学习与网络安全基础。
# 项目说明
课程：Python 程序设计（大二课程项目）
任务：基于神经网络实现多分类入侵检测系统
数据集：NSL‑KDD（改进版 KDD99）
模型：改进 MLP（256‑128‑64）+ Dropout + BatchNorm + L2 正则
功能：数据编码与标准化、模型训练、早停策略、性能指标（准确率 / 精确率 / 召回率 / F1）、训练曲线、混淆矩阵、特征重要性可视化
技术栈：Python、TensorFlow/Keras、Pandas、NumPy、Scikit‑learn、Matplotlib/Seaborn
# 运行方式
安装依赖：pip install -r requirements.txt
准备数据集并放置于指定路径
运行程序：test.py
自动生成模型、指标报告与可视化图片
---------------------------------------------------------------------------------
This project is a course assignment for Python Programming (sophomore level). It implements a 5‑class network intrusion detection system (Normal, DoS, Probe, R2L, U2R) using the NSL‑KDD dataset. The project adopts a modular design and uses an improved MLP to complete the full pipeline: data preprocessing, model construction, training, evaluation, and visualization. It helps consolidate Python programming, deep learning, and network security basics.
# Project Info
Course: Python Programming
Task: Neural network‑based multi‑class intrusion detection
Dataset: NSL‑KDD (improved KDD99)
Model: Improved MLP (256‑128‑64) + Dropout + BatchNorm + L2 regularization
Features: encoding, scaling, early stopping, accuracy/precision/recall/F1, training curves, confusion matrix, feature importance visualization
# Tech Stack
Python, TensorFlow/Keras, Pandas, NumPy, Scikit‑learn, Matplotlib, Seaborn
# How to Run
Install dependencies: pip install -r requirements.txt
Prepare the NSL‑KDD dataset
Run main script: test.py
Model, metrics, and visualizations will be generated automatically
