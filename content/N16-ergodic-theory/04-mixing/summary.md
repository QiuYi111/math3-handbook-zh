---
title: 本章小结
---

- 一个系统是遍历的，当且仅当$\mu(A \cap T^{-n}B)$的均值趋于$\mu(A)\mu(B)$。如果各项都如此收敛，则它是混合的。只需检验一个张成稠密的函数族即可。
- 马尔可夫移位是遍历的，当且仅当它的矩阵在正测度状态上的部分 $P_S$ 不可约；它是混合的，当且仅当 $P_S$ 是原始的。
- 满足$\det M \ne 0$的环面映射是遍历的，当且仅当没有特征值是单位根。这时它是混合的。
- 对于有界序列，$\lvert a_n \rvert$的平均值趋近于$0$当且仅当$a_n \to 0$在密度为$0$的集合外成立。
- 这些是等价的：$T$是弱混合的；$T \times T$是遍历的；$T \times T$是弱混合的；$T \times S$对每个遍历的$S$都是遍历的；每个特征函数是常数。
- 在弱混合系统中，$\prod_j f_j \circ T^{jn}$的平均值在$L^2$中趋于$\prod_j \int f_j \, d\mu$。
- Chacon 映射是弱混合的，但不是混合的。每一层的一部分在$h_n$步和$h_n + 1$步之后返回。
- 在弱拓扑中，弱混合的映射构成一个稠密$G_\delta$集，而混合的映射属于第一纲。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M$ | 环面映射的整数矩阵 | @sec:wmx-opening |
| $P_S$ | $P$ 中状态为$i$且 $\pi_i > 0$ 的那部分 | @sec:wmx-averages |
| $\mathbb{W}$ | Wiener 测度 | @sec:wmx-mixing |
| $\gamma_h$ | 距离 $h$ 处平均相关的上极限 | @sec:wmx-orders |
| $h_n$, $w_n$ | Chacon 映射中塔$n$的高度与层长 | @sec:wmx-chacon |
| $B_n$ | Chacon 映射中塔$n$的字 | @sec:wmx-chacon |
| $G$ | $[0, 1)$ 中保持$m$的可逆映射 | @sec:wmx-generic |
