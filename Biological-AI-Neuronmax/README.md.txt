# Enhanced-Biological-AI-Neuron
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![Status](https://img.shields.io/badge/Status-Stable-green.svg)

An enhanced Python implementation of biological AI neuron simulation, including Hodgkin-Huxley ion channel model, refractory period, synaptic delay, neural network connection and Hebbian learning.

（增强版生物AI神经元Python实现，包含霍奇金-赫胥黎离子通道模型、不应期、突触延迟、神经网络连接和赫布学习）

## 🌟 Key Features（核心特性）
### Basic Neuron Simulation
- Resting potential / threshold potential / action potential (all-or-none rule)
- Simplified Hodgkin-Huxley ion channel dynamics (Na⁺/K⁺/leak current)
- Absolute/relative refractory period mechanism
- Natural decay of membrane potential (ion channel leakage)

### Synaptic & Learning Features
- Synaptic delay (neurotransmitter diffusion simulation)
- Neurotransmitter decay and weighted input integration
- Adaptive Hebbian learning (learning rate adjusts with firing rate)
- Synaptic weight normalization (prevent numerical explosion)

### Network & Engineering
- Multi-neuron connection (simple neural network)
- Population activity visualization
- Comprehensive statistical analysis (firing rate, synaptic weight, etc.)
- Unit tests for core functions
- Performance monitoring (simulation time tracking)

## 📦 Installation（安装）
### Prerequisites
- Python 3.8 or higher
- NumPy & Matplotlib

### Install Dependencies
```bash
pip install -r requirements.txt