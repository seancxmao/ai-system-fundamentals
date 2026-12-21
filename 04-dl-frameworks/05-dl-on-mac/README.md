# DL on Mac

利用 Mac 作为本地深度学习开发平台：

* PyTorch + MPS：利用 Apple Silicon GPU 加速。
*  MLX：了解 Apple Silicon 上的新兴深度学习框架。

Explore deep learning development on macOS, focusing on local GPU acceleration with PyTorch MPS and an introduction to Apple's MLX framework. The project provides practical overviews and hands-on examples rather than an in-depth study of framework internals.

## 概念

* Apple Silicon 是硬件平台
* Metal 是 GPU 编程技术
* MPS 是构建在 Metal 之上的高性能计算库，PyTorch 的 mps 是使用MPS进行 GPU 计算的后端
* MLX-Metal 是面向 Apple GPU 的 Metal 后端组件，mlx 是机器学习框架的核心，它可以使用mlx-metal作为后端。

Metal 是苹果统一提供的底层 GPU 编程技术，而 PyTorch 和 MLX 各自实现了框架自己的 GPU 后端，都可以基于 Metal 利用 Apple GPU。

## MLX生态

* MLX 是机器学习框架的核心
* MLX-Metal 是面向 Apple GPU 的 Metal 后端组件
* MLX-LM 则是基于 MLX 构建的大语言模型工具库
* MLX-VLM: a package for inference and fine-tuning of Vision Language Models (VLMs) on your Mac using MLX.

