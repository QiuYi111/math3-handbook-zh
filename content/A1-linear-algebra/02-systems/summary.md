---
title: 本章小结
---

1. 线性方程组有两种看法。在行图里，每个方程是一条直线或一个平面，解是同时在它们上面的点。在列图里，解是一组权重，使各列的线性组合等于右端向量。
2. 方程组是$A\mathbf{x} = \mathbf{b}$，其中$A\mathbf{x}$是以$\mathbf{x}$的各分量为权重、把$A$的各列组合起来得到的向量。映射$\mathbf{x} \mapsto A\mathbf{x}$保持加法，也保持数乘。
3. 三种行变换（交换两行、把某一行乘以一个非零数、把某一行的倍数加到另一行）都可以撤销，并且不改变解集。用它们消元，再回代，就解出了开篇的谷物问题：三种作物每捆的产量分别是$9\frac{1}{4}$、$4\frac{1}{4}$和$2\frac{3}{4}$个计量单位。
4. 高斯-约旦算法将每一个矩阵化为简化行阶梯形，且这种形式是唯一的。它的主元就是矩阵的主元，其个数即为秩。
5. 主元列中的未知数是主元变量，其余的是自由变量。每个自由变量对应$A\mathbf{x} = \mathbf{0}$的一个特解，而$A\mathbf{x} = \mathbf{0}$的每个解都是这$n - \operatorname{rank} A$个特解的线性组合，且组合方式是唯一的。
6. $A\mathbf{x} = \mathbf{b}$有解当且仅当$\operatorname{rank}[A \mid \mathbf{b}] = \operatorname{rank} A$；否则，行化简会产生方程$0 = 1$。
7. 相容方程组的一般解是一个特解加上$A\mathbf{x} = \mathbf{0}$的所有解：$\mathbf{x} = \mathbf{x}_p + c_1\mathbf{s}_1 + \dots + c_k\mathbf{s}_k$。所以实系数的方程组可能无解、有一个解，或有无穷多个解。
8. 未知数比方程多的齐次方程组有$\mathbf{0}$以外的解。特解记录了自由列是怎样由主元列表示出来的。
9. 守恒定律给出线性方程组：电流的基尔霍夫定律、节点处的流量守恒、化学反应中的原子守恒。秩给出的是提供信息的方程个数，自由变量反映的是数据无法确定的部分。
10. 消元$n$个方程约需$\frac{2}{3}n^3$次运算。精确分数能得到精确答案；浮点运算会舍入，部分主元法可控制舍入误差，而接近奇异性系统的计算在任何数值运算中都十分敏感。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A\mathbf{x}$ | 矩阵与向量的乘积，是$A$各列的组合 | @sec:two-pictures |
| $a_{ij}$ | 第$i$行第$j$列的$A$项 | @sec:two-pictures |
| $[A \mid \mathbf{b}]$ | 增广矩阵 | @sec:elimination |
| $R_i \leftrightarrow R_j$ | 交换第$i$行与第$j$行 | @sec:elimination |
| $R_i \to cR_i$ | 将第$i$行乘以$c \ne 0$ | @sec:elimination |
| $R_i \to R_i + cR_j$ | 加上 $c$ 倍的第 $j$ 行到第 $i$ 行 | @sec:elimination |
| $A \sim B$ | $A$ 和 $B$ 行等价 | @sec:elimination |
| $\operatorname{rref}(A)$ | $A$的简化阶梯形 | @sec:row-reduction |
| $\operatorname{rank} A$ | $A$的秩，即主元的个数 | @sec:row-reduction |
| $\mathbf{s}_f$ | 自由变量的特解 $x_f$ | @sec:row-reduction |
| $\mathbf{x}_p$ | 一个特解 | @sec:general-solution |
