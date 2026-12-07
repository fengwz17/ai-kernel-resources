<a name="all-operators"></a>

<a name="全部-100-个算子索引"></a>

# 全部 100 个算子索引

编号沿用这批实现的编号，名称按实际计算内容说明。

| 编号 | 算子 | 类别 |
| --- | --- | --- |
| [001](operators/001.md#op-001) | 用一行乘一列：方阵乘法 | 矩阵与张量乘 |
| [002](operators/002.md#op-002) | 三个维度各不相同：矩形矩阵乘法 | 矩阵与张量乘 |
| [003](operators/003.md#op-003) | 多对矩阵各算各的：批量矩阵乘法 | 矩阵与张量乘 |
| [004](operators/004.md#op-004) | 每一行与同一个向量做点积：矩阵向量乘法 | 矩阵与张量乘 |
| [005](operators/005.md#op-005) | 每个元素乘同一个数：矩阵标量乘法 | 矩阵与张量乘 |
| [006](operators/006.md#op-006) | 输出很小、点积很长：用 Split-K 增加并行性 | 矩阵与张量乘 |
| [007](operators/007.md#op-007) | K 很短、输出很大：宽输出矩阵乘法 | 矩阵与张量乘 |
| [008](operators/008.md#op-008) | 尺寸不能整除分块：补零、计算、裁回结果 | 矩阵与张量乘 |
| [009](operators/009.md#op-009) | 更短的 K：细长输入也能生成大方阵 | 矩阵与张量乘 |
| [010](operators/010.md#op-010) | 多个批次共用一个权重矩阵：三维张量乘二维矩阵 | 矩阵与张量乘 |
| [011](operators/011.md#op-011) | 把高维收缩识别为矩阵乘法：四维张量投影 | 矩阵与张量乘 |
| [012](operators/012.md#op-012) | 用一个向量缩放矩阵各行：对角矩阵乘法 | 矩阵与张量乘 |
| [013](operators/013.md#op-013) | 输入对称，不代表乘积对称：对称矩阵输入的乘法 | 矩阵与张量乘 |
| [014](operators/014.md#op-014) | 只保留乘积的上三角：矩阵乘法加 triu | 矩阵与张量乘 |
| [015](operators/015.md#op-015) | 只保留下三角，并让计算块负责成对清零：matmul 加 tril | 矩阵与张量乘 |
| [016](operators/016.md#op-016) | 左矩阵转置后再乘：AᵀB | 矩阵与张量乘 |
| [017](operators/017.md#op-017) | 两行向量做点积：ABᵀ | 矩阵与张量乘 |
| [018](operators/018.md#op-018) | 两个输入都在公式中转置：AᵀBᵀ | 矩阵与张量乘 |
| [019](operators/019.md#op-019) | 把负数变成零：ReLU | 逐元素与激活 |
| [020](operators/020.md#op-020) | 给负数保留一条小斜率：LeakyReLU | 逐元素与激活 |
| [021](operators/021.md#op-021) | 把数值压到零和一之间：Sigmoid | 逐元素与激活 |
| [022](operators/022.md#op-022) | 平滑地接近正负一：Tanh | 逐元素与激活 |
| [023](operators/023.md#op-023) | 把一整行变成权重：Softmax | Softmax 与 LogSoftmax |
| [024](operators/024.md#op-024) | 直接计算对数权重：LogSoftmax | Softmax 与 LogSoftmax |
| [025](operators/025.md#op-025) | 用 Sigmoid 给输入加权：Swish | 逐元素与激活 |
| [026](operators/026.md#op-026) | 按平滑概率权重缩放输入：GELU | 逐元素与激活 |
| [027](operators/027.md#op-027) | 带固定缩放的指数激活：SELU | 逐元素与激活 |
| [028](operators/028.md#op-028) | 用三段直线形成权重：HardSigmoid | 逐元素与激活 |
| [029](operators/029.md#op-029) | 平滑地替代截断：Softplus | 逐元素与激活 |
| [030](operators/030.md#op-030) | 用绝对值构造平滑压缩：Softsign | 逐元素与激活 |
| [031](operators/031.md#op-031) | 用指数处理负半轴：ELU | 逐元素与激活 |
| [032](operators/032.md#op-032) | 把数值限制在固定区间：HardTanh | 逐元素与激活 |
| [033](operators/033.md#op-033) | 同一通道一起统计：BatchNorm 批归一化 | 归一化 |
| [034](operators/034.md#op-034) | 每张图的每个通道单独统计：InstanceNorm | 归一化 |
| [035](operators/035.md#op-035) | 把若干通道放在一组：GroupNorm | 归一化 |
| [036](operators/036.md#op-036) | 在每个空间位置跨通道求均方根：RMSNorm | 归一化 |
| [037](operators/037.md#op-037) | 用整张张量的长度缩放：Frobenius 范数归一化 | 归一化 |
| [038](operators/038.md#op-038) | 除以平均绝对值：本题的 L1 归一化 | 归一化 |
| [039](operators/039.md#op-039) | 把每一行变成单位长度：L2 归一化 | 归一化 |
| [040](operators/040.md#op-040) | 对每个样本的全部元素做归一化：LayerNorm | 归一化 |
| [041](operators/041.md#op-041) | 一维最大池化 MaxPool1d | 池化 |
| [042](operators/042.md#op-042) | 二维最大池化 MaxPool2d | 池化 |
| [043](operators/043.md#op-043) | 三维最大池化 MaxPool3d | 池化 |
| [044](operators/044.md#op-044) | 一维平均池化 AvgPool1d | 池化 |
| [045](operators/045.md#op-045) | 二维平均池化 AvgPool2d | 池化 |
| [046](operators/046.md#op-046) | 三维平均池化 AvgPool3d | 池化 |
| [047](operators/047.md#op-047) | 把同一列的数加起来：沿一个维度求和 | 归约与索引归约 |
| [048](operators/048.md#op-048) | 先相加、再除以个数：沿一个维度求平均 | 归约与索引归约 |
| [049](operators/049.md#op-049) | 每列挑一个最大值：最大值归约 | 归约与索引归约 |
| [050](operators/050.md#op-050) | 用大窗口提取图像特征：11×11、步幅 4 的二维卷积 | 卷积家族 |
| [051](operators/051.md#op-051) | 不仅找最大值，还要返回位置：argmax | 归约与索引归约 |
| [052](operators/052.md#op-052) | 不仅找最小值，还要返回位置：argmin | 归约与索引归约 |
| [053](operators/053.md#op-053) | 每列保留最小的数：最小值归约 | 归约与索引归约 |
| [054](operators/054.md#op-054) | 一次复用四行输出：3×3×3 三维卷积 | 卷积家族 |
| [055](operators/055.md#op-055) | 把许多 3×3 窗口一起相乘：二维卷积 | 卷积家族 |
| [056](operators/056.md#op-056) | 窗口宽度增大后怎样搬数据：5×7 二维卷积 | 卷积家族 |
| [057](operators/057.md#op-057) | 把重叠贡献收集到输出：3×3 二维转置卷积 | 卷积家族 |
| [058](operators/058.md#op-058) | 从输出反查输入：3×5×7 三维转置卷积 | 卷积家族 |
| [059](operators/059.md#op-059) | 宽度只有 10 时怎样读数据：3×3×1 三维卷积 | 卷积家族 |
| [060](operators/060.md#op-060) | 用滚动行缓存处理长方体窗口：3×5×7 三维卷积 | 卷积家族 |
| [061](operators/061.md#op-061) | 把深度和高度合并编码：3×3×3 转置卷积 | 卷积家族 |
| [062](operators/062.md#op-062) | 九列窗口如何分组提交矩阵运算：5×9 二维卷积 | 卷积家族 |
| [063](operators/063.md#op-063) | 只有 16 个输入通道时怎样缩短计算：3×3 卷积 | 卷积家族 |
| [064](operators/064.md#op-064) | 一维转置卷积如何使用 64 通道批量搬运 | 卷积家族 |
| [065](operators/065.md#op-065) | 把 3×7 转置卷积的准备工作也并行化 | 卷积家族 |
| [066](operators/066.md#op-066) | 把相邻两列一起算：另一种 3×5×7 三维卷积 | 卷积家族 |
| [067](operators/067.md#op-067) | 把长序列看成一行图像：长度 3 的一维卷积 | 卷积家族 |
| [068](operators/068.md#op-068) | 长方体窗口怎样压成十五行：3×5×5 转置卷积 | 卷积家族 |
| [069](operators/069.md#op-069) | 一个线程块连续处理两片输出：3×5 转置卷积 | 卷积家族 |
| [070](operators/070.md#op-070) | 输出通道较少时旋转矩阵块：3×3×3 转置卷积 | 卷积家族 |
| [071](operators/071.md#op-071) | 让全部权重留在共享内存：3×3 转置卷积 | 卷积家族 |
| [072](operators/072.md#op-072) | 按奇偶位置拆开计算：分组、步幅 2 的三维转置卷积 | 卷积家族 |
| [073](operators/073.md#op-073) | 先改变布局再调用框架：三维转置卷积的混合实现 | 卷积家族 |
| [074](operators/074.md#op-074) | 系数间隔 3 的五点转置卷积 | 卷积家族 |
| [075](operators/075.md#op-075) | 先识别恒为零的行：步幅 2×3 的分组转置卷积 | 卷积家族 |
| [076](operators/076.md#op-076) | 用三个余数序列化简取数：步幅 3、膨胀 4 的一维卷积 | 卷积家族 |
| [077](operators/077.md#op-077) | 只在奇数三维网格上求和：步幅与膨胀率同为 2 | 卷积家族 |
| [078](operators/078.md#op-078) | 有补零参数时保留行边界：3×7 转置卷积 | 卷积家族 |
| [079](operators/079.md#op-079) | 把计算值与旁边的零一起写：一维稀疏转置卷积 | 卷积家族 |
| [080](operators/080.md#op-080) | 窗口间隔变大但系数数量不变：5×9 膨胀卷积 | 卷积家族 |
| [081](operators/081.md#op-081) | 窗口之间不重叠时按小格子计算：步幅 5 转置卷积 | 卷积家族 |
| [082](operators/082.md#op-082) | 每个通道独立看邻居：3×3 深度卷积 | 卷积家族 |
| [083](operators/083.md#op-083) | 把两行留在寄存器里：3×1 深度卷积 | 卷积家族 |
| [084](operators/084.md#op-084) | 向相邻线程借两个数：3×3 深度卷积的寄存器版本 | 卷积家族 |
| [085](operators/085.md#op-085) | 横向滚动复用：3×7 深度卷积 | 卷积家族 |
| [086](operators/086.md#op-086) | 先看邻居，再混合通道：深度可分离卷积 | 卷积家族 |
| [087](operators/087.md#op-087) | 让 1×1 卷积的权重复用四次：逐点卷积 | 卷积家族 |
| [088](operators/088.md#op-088) | 把一串激活表达式放进一个 kernel：minGPT NewGELU | 逐元素与激活 |
| [089](operators/089.md#op-089) | 累积求和 Cumsum | 前缀扫描 |
| [090](operators/090.md#op-090) | 累积乘积 Cumprod | 前缀扫描 |
| [091](operators/091.md#op-091) | 反向累积求和 Reverse Cumsum | 前缀扫描 |
| [092](operators/092.md#op-092) | 不包含当前位置的累积和 Exclusive Cumsum | 前缀扫描 |
| [093](operators/093.md#op-093) | 带掩码的累积和 Masked Cumsum | 前缀扫描 |
| [094](operators/094.md#op-094) | 均方误差 MSE Loss | 损失函数 |
| [095](operators/095.md#op-095) | 交叉熵损失 Cross Entropy Loss | 损失函数 |
| [096](operators/096.md#op-096) | 平滑 L1 损失 Smooth L1 Loss | 损失函数 |
| [097](operators/097.md#op-097) | 根据相关程度混合信息：缩放点积注意力 | 缩放点积注意力 |
| [098](operators/098.md#op-098) | KL 散度损失 KL Divergence Loss | 损失函数 |
| [099](operators/099.md#op-099) | 三元组间隔损失 Triplet Margin Loss | 损失函数 |
| [100](operators/100.md#op-100) | 间隔损失 Hinge Loss | 损失函数 |

<a name="optimization-index"></a>
