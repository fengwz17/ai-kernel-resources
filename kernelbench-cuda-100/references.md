<a name="性能测量与延伸阅读"></a>

# 性能测量与延伸阅读

<a name="怎样比较性能与数值结果"></a>

## 1. 怎样比较性能与数值结果

本教程中的输入形状、耗时和加速比仅用于说明特定环境下的实现与比较，不构成适用于其他 GPU、软件版本或输入配置的性能保证。比较时应记录硬件、PyTorch/CUDA 版本、数据类型、输入形状和计时方法，并在相同条件下测量。

计时应覆盖完整调用，包括内存分配、数据打包、多个内核和库调用；如果要比较某一优化的收益，应保持其余因素一致。阅读代码与实际运行结果需要分别检查。

数值分析可以分成三层：先写出实数上的计算规则，再列出输入转换和中间存储格式，最后分析计算顺序与舍入。实际研究应根据用途选择逐位相等、给定误差范围或其他数值要求。[PyTorch 数值精度说明](https://docs.pytorch.org/docs/2.9/notes/numerical_accuracy.html)

<a name="完整源码与延伸阅读"></a>

## 2. 完整源码与延伸阅读

100 个算子均提供 PyTorch 参考、Python 入口和 CUDA 三份完整源码。点击各算子文档末尾的源码入口即可展开阅读；网页版保留原有的源码切换器。

本页的 PyTorch 参考实现来自 [KernelBench](https://github.com/ScalingIntelligence/KernelBench/tree/423217d9fda91e0c2d67e4a43bf62f96f6d104f1)。其 [原始 MIT 版权与许可声明](https://github.com/ScalingIntelligence/KernelBench/blob/423217d9fda91e0c2d67e4a43bf62f96f6d104f1/LICENSE)全文保留如下。

<details>

<summary>KernelBench 原始 MIT 版权与许可声明（全文）</summary>

```text
MIT License

Copyright (c) 2023 Anne Ouyang, Simon Guo, Azalia Mirhoseini
Scaling Intelligence Lab, Stanford University

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

- [CUDA C++ Programming Guide 12.8](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-c-programming-guide/index.html)：线程、内存和同步的正式说明。

- [CUDA C++ Best Practices Guide 12.8](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-c-best-practices-guide/index.html)：访存、资源使用与性能分析。

- [Hopper Tuning Guide](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html)：本页实现使用的 TMA 等硬件功能。

- [PTX 指令文档](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html)：矩阵指令、异步操作和等待指令。

- [PyTorch 2.9 张量视图](https://docs.pytorch.org/docs/2.9/tensor_view.html)：形状、步长、转置与共享存储。

- [PyTorch 2.9 数值精度说明](https://docs.pytorch.org/docs/2.9/notes/numerical_accuracy.html)：浮点计算顺序和不同计算后端的数值行为。

- [PyTorch 2.9 神经网络模块](https://docs.pytorch.org/docs/2.9/nn.html)：卷积、归一化、池化与损失接口。

- [PyTorch 2.9 SDPA 接口](https://docs.pytorch.org/docs/2.9/generated/torch.nn.functional.scaled_dot_product_attention.html)：注意力参数和实现选择。

- [FlashAttention 原论文](https://arxiv.org/abs/2205.14135)：按块计算注意力、减少中间数据读写的方法。

KernelBench / PyTorch / CUDA 对照教程
