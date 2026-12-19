# Datasets in Action

## Setup

```
uv init --python 3.12
uv add jupyterlab scikit-learn pandas torch torchvision datasets tensorflow tensorflow-datasets
```

## MNIST Dataset

### 数据集背景

MNIST（Modified National Institute of Standards and Technology）是经典的手写数字识别数据集，由 Yann LeCun 等人整理发布，广泛用于机器学习和深度学习的入门教学、算法验证与模型基准测试。它也是早期图像分类研究中具有代表性的数据集。

### 核心内容

MNIST 包含 70,000 张灰度手写数字图像，其中训练集 60,000 张，测试集 10,000 张。每张图像大小为 28×28 像素，像素值为 0～255，标签为 0～9，共 10 个类别。它是一个典型的监督学习分类数据集。

### 常见加载方式

* scikit-learn：使用 `sklearn.datasets.fetch_openml("mnist_784", version=1)` 从 OpenML 获取数据集，直接返回 NumPy 数组，适合传统机器学习实验和数据分析。
* PyTorch：使用 `torchvision.datasets.MNIST` 下载和加载，支持 Dataset、DataLoader 及数据变换。
* TensorFlow：使用 `tf.keras.datasets.mnist.load_data()`，直接获得 NumPy 格式的训练集和测试集。
* Hugging Face：使用 `datasets.load_dataset("ylecun/mnist")`，支持数据集缓存、切分及多种框架的数据格式转换。
* 原始文件解析：从 MNIST 官方发布的 IDX 文件入手，理解二进制文件格式、数据存储结构及图像解析过程。

### 其他说明

MNIST 的原始图像文件采用 IDX 二进制格式。不同工具库可能提供不同的数据组织形式，例如 `(N, 28, 28)` 或 `(N, 784)`，使用时需要关注数据类型、像素归一化、维度布局及标签格式。虽然 MNIST 已较为简单，但其完整的数据加载与预处理流程仍是理解机器学习数据管道的良好起点。
