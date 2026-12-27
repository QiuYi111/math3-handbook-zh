---
title: 本章小结
---

- $X[k]$对应频率$\frac{kF}{N}$，是截断信号变换的一个样本。补零得到同一曲线的更多样本（@prop:fftp-bins）。
- 截断会使每个单音按窗函数的变换展宽（@prop:fftp-leakage）。汉宁窗的旁瓣比主瓣峰值低$-31$dB，代价是主瓣宽度加倍。余弦窗会混合相邻的频率单元（@prop:fftp-cosine-windows）。
- 当$N = N_1 N_2$时，变换可分解为较短的变换，它们之间带有相位因子（@thm:fftp-cooley-tukey）。对于$N$的质因数，运算量的阶为$N(p_1 + \dots + p_r)$（@alg:fftp-mixed）。实信号的运算量为一半（@prop:fftp-real）。
- 任意长度的信号，都可用一个啁啾做卷积来计算变换，运算量的阶为$N \log N$（@thm:fftp-bluestein，@alg:fftp-bluestein）。
- 一个长信号被分块滤波，且重叠的输出结果相加（@prop:fftp-overlap-add，@alg:fftp-overlap-add）。
- 循环矩阵在傅里叶基下是对角矩阵，而托普利茨矩阵是某个循环矩阵中的一个块（@prop:fftp-toeplitz-product）。若生成函数为正且属于维纳代数，则使用斯特朗预处理子时，共轭梯度法的迭代步数不随$N$增长（@thm:fftp-circulant-preconditioner）。
- 若旋转因子舍入正确，基2变换的相对误差在2-范数下至多约为$4.83\, u \log_2 N$（@thm:fftp-rounding）。
- 高斯白噪声的纵坐标相互独立，并且在两个端点之间的各个纵坐标都服从均值为$\sigma^2$的指数分布，对每个$N$都成立（@thm:fftp-periodogram）。由$K$段相互独立的数据段求平均，所得均值的方差为$\frac{\sigma^4}{K}$（@prop:fftp-averaging，@alg:fftp-welch）。
- 如果已知$\sigma^2$，则511个噪声纵坐标中最大的一个超过$9.207\, \sigma^2$的概率为$0.05$（@prop:fftp-largest-ordinate）。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $X[k]$ | 记录 $x$ 的离散傅里叶变换的第 $k$ 项，不带系数 | @sec:fftp-opening |
| $\hat r$ | 长度为$N$的矩形窗的变换 | @sec:fftp-windows |
| $\hat w$ | 窗函数$w$的变换 | @sec:fftp-windows |
| $T_N$ | 元素为$t[j - k]$的$N \times N$阶Toeplitz矩阵 | @sec:fftp-toeplitz |
| $C_N$ | 对应于$T_N$的Strang循环矩阵 | @sec:fftp-toeplitz |
| $I[k]$ | 周期图的纵坐标$k$ | @sec:fftp-periodogram |
