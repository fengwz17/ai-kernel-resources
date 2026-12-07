<a name="术语速查英文名称在代码中表示什么"></a>

# 术语速查：英文名称在代码中表示什么

| 名称或缩写 | 英文全称或来源 | 中文解释 |
| --- | --- | --- |
| operator | operator | 算子，规定输入怎样变成输出的计算单元 |
| kernel | kernel | 由许多 GPU 线程执行的内核函数 |
| host / device | host / device | 主机端通常指 CPU 一侧；设备端通常指 GPU 一侧 |
| CPU | Central Processing Unit | 中央处理器 |
| GPU | Graphics Processing Unit | 图形处理器，也用于并行数值计算 |
| CUDA | NVIDIA CUDA 平台 | NVIDIA 提供的 GPU 编程平台和工具体系 |
| grid / block | grid / thread block | 网格是一次启动的全部线程块；线程块是一组可协作线程 |
| CTA | Cooperative Thread Array | 协作线程数组，在本文中对应线程块 |
| warp / lane | warp / lane | 线程束包含 32 个线程；lane 是线程束内的编号 |
| warpgroup | warp group | 在本文的矩阵指令中，四个线程束组成的 128 线程协作组 |
| SM | Streaming Multiprocessor | 流式多处理器，GPU 中执行线程块的硬件计算单元 |
| SIMT | Single Instruction, Multiple Threads | 单指令、多线程的执行方式 |
| register | register | 寄存器，保存线程使用的局部值 |
| shared memory | shared memory | 共享内存，由同一线程块协作使用的片上存储 |
| bank | memory bank | 存储体；共享内存分成多个存储体，同时访问的分布会影响效率 |
| global memory | global memory | 全局内存，保存输入、输出和较大的中间数组 |
| HBM | High Bandwidth Memory | 高带宽内存，一些 GPU 使用的显存技术 |
| 缓存中的 L1 / L2 | Level 1 / Level 2 cache | 一级、二级缓存，硬件用于复用最近访问的数据 |
| 范数中的 L1 / L2 | L1 / L2 norm | L1 范数通常指绝对值之和，L2 范数指平方和的平方根；具体归一化以参考公式为准 |
| stream | CUDA stream | 执行流，按顺序提交 GPU 操作的队列 |
| shape / stride | shape / stride | 各维长度 / 沿一维前进一个位置时的元素地址间隔 |
| dtype | data type | 数据类型，如 float32、float16、int64 |
| NCHW | N、C、H、W | 图片数、通道数、高、宽这四个逻辑维度 |
| NCDHW | N、C、D、H、W | 增加深度 D 的五维图像张量 |
| NHWC / NDHWC | 通道 C 放在末尾的轴顺序 | 常用于描述通道相邻的物理存放顺序；读取时以实际步长为准 |
| channels-last | channels last | 让同一空间位置的通道在内存中相邻的布局 |
| FP32 / FP16 / FP64 | 32 / 16 / 64-bit floating point | 32 / 16 / 64 位浮点数 |
| BF16 | Brain Floating Point 16 | 16 位浮点格式，指数位与 FP32 一样多，有效数字较少 |
| TF32 | TensorFloat-32 | 用于部分 Tensor Core 计算的数值精度模式 |
| FMA | Fused Multiply-Add | 融合乘加，乘法和加法合在一次舍入中完成 |
| GEMM | General Matrix Multiplication | 通用矩阵乘法 |
| MMA | Matrix Multiply-Accumulate | 矩阵乘累加 |
| WGMMA | Warpgroup Matrix Multiply-Accumulate | 线程束组参与的矩阵乘累加指令 |
| TMA | Tensor Memory Accelerator | 张量内存加速器，按描述符搬运张量片段 |
| PTX | Parallel Thread Execution | CUDA 编译和部分内联代码使用的底层虚拟指令形式 |
| Tensor Core | Tensor Core | GPU 中执行特定矩阵运算的专用单元 |
| tile / fragment | tile / fragment | 分块数据 / 矩阵指令分配给某线程的部分结果或操作数 |
| BM、BN、BK | block sizes along M、N、K | 输出行、输出列、点积方向的分块长度 |
| split-K | split along K | 把长点积沿 K 分段，由不同线程块计算后合并 |
| reduction | reduction | 归约，把一组输入合并成较少结果 |
| scan / carry | prefix scan / carry | 前缀计算 / 前一组传给后一组的累计值 |
| shuffle | warp shuffle | 在线程束内交换线程寄存器中的值 |
| padding | padding | 填充；可能指卷积边界补零，也可能指为分块补齐存储长度 |
| dilation | dilation | 膨胀率，卷积核相邻采样点在输入中的间隔 |
| halo | halo region | 相邻窗口计算需要额外读取的边缘区域 |
| im2col | image to columns | 把图像中的窗口组织成矩阵行或列的操作 |
| implicit GEMM | implicit matrix multiplication | 在分块内按卷积坐标取数，不保存完整窗口展开矩阵 |
| swizzle | address swizzle | 置换部分地址位，改变共享内存的访问分布 |
| mbarrier / phase | memory barrier / phase | 异步搬运使用的同步对象 / 区分重复使用轮次的状态 |
| guard / fallback | guard / fallback | 选择某条实现分支的条件检查 / 条件不满足时的备用计算 |
| cuBLAS / cuBLASLt | CUDA Basic Linear Algebra Subprograms / lightweight API | NVIDIA 的线性代数库，以及可配置矩阵布局等参数的矩阵计算接口 |
| SDPA | Scaled Dot Product Attention | 缩放点积注意力 |
| ReLU | Rectified Linear Unit | 线性整流函数，把负数变成零 |
| GELU | Gaussian Error Linear Unit | 高斯误差线性单元，一种激活函数 |
| SELU | Scaled Exponential Linear Unit | 缩放指数线性单元 |
| ELU | Exponential Linear Unit | 指数线性单元 |
| RMS | Root Mean Square | 均方根，先求平方的均值，再开平方 |
| MSE | Mean Squared Error | 均方误差 |
| KL | Kullback–Leibler divergence | 用于比较概率分布的散度 |
| NLL | Negative Log-Likelihood | 负对数似然，交叉熵计算中出现的损失形式 |
| FTZ | Flush To Zero | 把某些极小浮点数按零处理的模式，例如编译选项 `--ftz=false` 关闭这一选项 |
| CUB | CUDA C++ 并行原语库 | 提供线程块归约、扫描等基础并行组件 |
| API | Application Programming Interface | 程序之间调用功能的接口 |
| FLOP / FLOPS | Floating Point Operation / Operations Per Second | 一次浮点运算 / 每秒浮点运算次数 |
| KiB / MiB / GiB | 二进制容量单位 | 分别是 $2^{10}$、$2^{20}$、$2^{30}$ 字节 |

<a name="version-notes"></a>
