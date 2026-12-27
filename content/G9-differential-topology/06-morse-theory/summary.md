---
title: 本章小结
---

- 在临界点处，二阶导数构成切空间上的一个对称双线性形式。若这个形式是非退化的，就称该点是非退化的；而指标是负方向的个数（@def:mrse-index）。
- 在指标为$\lambda$的非退化临界点附近，函数在适当的坐标系中形如$f(p) - x_1^2 - \dots - x_\lambda^2 + x_{\lambda+1}^2 + \dots + x_n^2$（@thm:mrse-morse-lemma）。所以这样的点是孤立的（@cor:mrse-isolated）。
- 对于$\mathbb{R}^N$的子流形，以及几乎每个$\mathbf{a}$，函数$f + \mathbf{a} \cdot \mathbf{x}$都是莫尔斯函数（@thm:mrse-existence）。每个无边流形都有一个下有界的恰当莫尔斯函数（@cor:mrse-proper）。在满足$\partial X = V \sqcup V'$的紧流形上，存在这样一个函数：它在$V$上取值$0$，在$V'$上取值$1$（@cor:mrse-cobordism）。
- 设$\partial X = \emptyset$。若$f^{-1}([a, b])$紧致且不含临界点，则它微分同胚于$f^{-1}(a) \times [a, b]$，且$X_a$是$X_b$的形变收缩（@thm:mrse-regular-interval）。
- 一个类梯度场给每个指标为$\lambda$的临界点配上一个$\lambda$维的下降圆盘和一个$n - \lambda$维的上升圆盘（@def:mrse-discs，@prop:mrse-discs）。
- 一个闭流形若存在一个仅有两个临界点的莫尔斯函数，则它同胚于一个球面（@thm:mrse-reeb）。
- 指标为$\lambda$的临界点附着一个$\lambda$维胞腔，差一个同伦（@thm:mrse-cell）。因此，闭流形同伦等价于一个CW复形，每个临界点对应一个胞腔（@thm:mrse-cw）。
- 临界点的个数$c_k$和贝蒂数满足强不等式$c_k \geq b_k$，以及$\sum (-1)^k c_k = \chi(M)$（@thm:mrse-inequalities）。如果任意两个指标之差都不等于$1$，那么$H_k(M; \mathbb{Z})$是秩为$c_k$的自由群（@cor:mrse-lacunary）。
- 函数$\sum j|z_j|^2$在$\mathbb{C}P^n$上的指标为$0, 2, \dots, 2n$（@ex:mrse-cpn），迹$\operatorname{tr}(DX)$在$SO(3)$上的指标为$0, 1, 2, 3$（@ex:mrse-so3）。
- 在复维数为$n$的非奇异仿射簇上，距离的平方只有不超过$n$的指标。所以这个簇同伦等价于一个维数至多为$n$的有限CW复形（@prop:mrse-half-index，@thm:mrse-affine-varieties）。
- 计算机用平方上的两次检验，找出三角多项式的所有临界点（@alg:mrse-critical-points）。在胞腔复形上，离散梯度代替函数，临界胞腔给出同调（@thm:mrse-discrete，@alg:mrse-discrete-gradient）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Hess}_p f$ | $f$在临界点$p$处的海森矩阵 | @sec:mrse-lemma |
| $X_a$ | $X$上的点中，$f$不超过$a$的点 | @sec:mrse-regular |
| $D_-(p)$, $D_+(p)$ | 临界点$p$的下降圆盘和上升圆盘 | @sec:mrse-regular |
| $S_-(p)$, $S_+(p)$ | 这两个圆盘的边界球面 | @sec:mrse-regular |
| $c_\lambda$ | 指标为$\lambda$的临界点的个数 | @sec:mrse-cells |
| $L_p$ | 点 $p$ 到某点的距离平方 | @sec:mrse-affine |
| $[\sigma : \tau]$ | 胞腔$\tau$在$\sigma$的边界中的系数 | @sec:mrse-computing |
| $n(\sigma, \tau)$ | 从$\sigma$到$\tau$的各条路径的权重之和 | @sec:mrse-computing |
