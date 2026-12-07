# 从零开始读懂 PyTorch 与 CUDA 算子 · 100 例

本目录为[网页版教程](https://fengwz17.github.io/blog/kernelbench-cuda-100/)的 Markdown 版本，保留正文、插图、公式、代码示例和完整源码（各算子文档内折叠展示）。

## 阅读目录

- [基础知识](basics.md)
- [按类别学习：100 个真实算子](categories.md)
  - [第一类：逐元素与激活](categories/01-pointwise.md)
  - [第二类：归约与索引归约](categories/02-reduction.md)
  - [第三类：Softmax 与 LogSoftmax](categories/03-softmax.md)
  - [第四类：归一化](categories/04-normalization.md)
  - [第五类：池化](categories/05-pooling.md)
  - [第六类：矩阵与张量乘](categories/06-matrix.md)
  - [第七类：卷积家族](categories/07-convolution.md)
  - [第八类：前缀扫描](categories/08-scan.md)
  - [第九类：损失函数](categories/09-loss.md)
  - [第十类：缩放点积注意力](categories/10-attention.md)
- [全部 100 个算子索引](operator-index.md)
- [读完代码以后，怎样继续学习和研究](further-study.md)
- [术语速查](glossary.md)
- [性能测量、完整源码、版权许可与延伸阅读](references.md)

以下教程完全由 AI 撰写。PyTorch 参考实现来自 KernelBench，原始 MIT 版权与许可声明详见[参考资料](references.md)。
