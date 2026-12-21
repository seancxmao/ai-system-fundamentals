# AI System Fundamentals

## AI Systems Overview

现代AI的核心是深度学习，AI System本质上就是Machne Learning System。

什么是Machne Learning System？Reddi教授在《Introduction to Machine Learning Systems》一书中，给出了ML Systems的一个定义，这个定义将数据、算法和硬件视为三大要素，相辅相成。

> Machine learning systems are software systems whose core behavior is determined by parameters learned from data rather than explicitly programmed rules, making performance a function of data quality, algorithm choice, and hardware capacity simultaneously.

ML Systems在整个AI生态中处于什么位置呢？Reddi教授给出了一个非常形象的比喻。整个AI生态从Silicon到Mission分为4层，Systems位于Hardware和Workloads之间。（这个比喻见vol1 0.7.2版，最新的版本中已经没有）

* Hardware (The Silicon). The physical foundation (The Engine)。硬件比作引擎。
* Systems (The Platforms). The integrated deployment unit (The Car). 系统比作整车。
* Workloads (The Models). The algorithmic demand (The Route). 工作负载比作路线。
* Missions (The Scenarios). The application context (The Destination). 任务比作目的地。

ML Systems是怎么构建和运转起来的呢？Reddi教授给出了ML Systems stack. 硬件的前提，既是enabler也是constraints。框架对硬件提供了抽象，既方便开发模型，也针对硬件进行优化。模型需要经过训练，才能服务和运维。最终开发AI应用。

<div align="center">
    <img src="images/mlsys-stack.png" width="320">
</div>

## 项目简介

AI系统的内容非常庞大，本项目的目标，不是面面俱到，也不是深入透彻，而是建立现代AI系统的大局观，掌握底层的基本原理，为进一步深入打下基础。

首先了解AI的大局（01-big-picture），从宏观层面认识AI与深度学习的发展、技术格局和演进趋势。

* 01-ai-landscape
* 02-dl-landscape

然后进入科学计算（02-scientific-computing），学习数值计算、数据处理、科学可视化与科学分析的基本方法和工具，并进一步了解传统机器学习的常用算法与实践，为深度学习打下计算与方法基础。

* 01-numpy-in-action
* 02-pandas-in-action
* 03-matplotlib-in-action
* 04-scipy-in-action
* 05-sklearn-in-action

接着研究深度学习的基本原理（03-dl-fundamentals），不依赖深度学习框架，通过理论学习和从零实现，理解神经网络的基本工作机制。

* 01-math-for-dl
* 02-nn-from-scratch

在此基础上，进入深度学习框架（04-dl-frameworks），通过主流框架的概览与实践，了解如何将算法原理转化为实际模型，建立对深度学习计算体系的直觉。

* 01-pytorch-in-action
* 02-pytorch-compiler
* 03-jax-in-action
* 04-tensorflow-in-action
* 05-dl-on-mac

最后研究GPU计算（05-gpu-computing），从硬件架构和并行计算的角度，理解深度学习高效执行的底层基础。

* 01-gpu-architecture
* 02-cuda-in-action
* 03-triton-in-action

## Summary

通过这个项目，建立对 AI Systems 整体技术版图的初步认识，理解从科学计算、深度学习算法与框架，到 GPU 计算的基础技术体系。在此基础上，进一步选择细分领域深入探索，重点聚焦 Inference Engineering，以 LLM Inference and Serving 为核心方向，并以 Performance Engineering 为主要关注点。

各项目之间形成相互关联的学习路径：

* [understanding-ai-workloads](https://github.com/seancxmao/understanding-ai-workloads)：从计算任务出发，理解 AI Workloads 的特点与演进。LLM 是当前最重要的 AI Workloads 之一，对其计算特征的理解是深入 Inference and Serving 的前提。
* [inference-deep-dive](https://github.com/seancxmao/inference-deep-dive)：聚焦 LLM Inference and Serving，深入研究推理引擎、Serving Runtime 与生产环境中的系统设计。
* [dl-framework-internals](https://github.com/seancxmao/dl-framework-internals)：作为连接模型与底层执行的桥梁，深入理解深度学习框架的内部机制，以及模型执行、算子调度和计算优化。
* [gpu-programming](https://github.com/seancxmao/gpu-programming)：向下探索 GPU 编程与 Kernel 实现，理解高性能计算的底层基础，为 Inference Performance Optimization 提供技术支撑。

整体上，以 Workloads 为问题驱动，以 Inference 为核心领域，以 Performance Engineering 为关注重点，沿着 DL Framework Internals 向下连接 GPU Programming，逐步建立从上层计算任务到下层硬件执行的系统性认识。

## References

**《Introduction to Machine Learning Systems》**

Introduction to Machine Learning Systems. Vijay Janapa Reddi. 2026.

**《AI Systems Performance Engineering》**

AI Systems Performance Engineering: Optimizing Model Training and Inference Workloads with GPUs, CUDA, and PyTorch. Chris Fregly. 2025. O'Reilly.

**《Hands-On LLM Serving and Optimization》**

Hands-On LLM Serving and Optimization: Hosting LLMs at Scale. Chi Wang and Peiheng Hu. 2026.
