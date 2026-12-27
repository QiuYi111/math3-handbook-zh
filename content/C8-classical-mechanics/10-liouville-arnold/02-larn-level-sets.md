---
title: 公共等值集
---

设$F = (F_1, \dots, F_n) \colon N \to \mathbb{R}^n$为$H$的相互对合的积分。对于$f \in \mathbb{R}^n$，令
$$ M_f = F^{-1}(f) = \{x \in N \mid F_1(x) = f_1, \dots, F_n(x) = f_n\} . $$ {#eq:larn-level-set}
每一个从$M_f$开始的运动都保持在$M_f$中。

## 正则分量

一个等值集可以有多个连通分支，其中一些可能包含非正则点。我们每次处理一个分支。

::: definition def:larn-regular-component (正则分支)
$M_f$的一个正则分支是$M_f$的一个连通分支$\mathcal{T}$，使得$dF_1, \dots, dF_n$在$\mathcal{T}$的每一点处都线性无关。
:::

::: lemma lem:larn-regular-component (正则分支是流形)
$M_f$的正则分支$\mathcal{T}$是$N$的连通的嵌入子流形，维数为$n$。它在$M_f$中既开又闭，且$T_x\mathcal{T} = \ker dF_x$。
:::

::: proof
设$V \subseteq N$为正则点组成的开集。则$f$是$F|_V$的正则值。由@thm:sie-regular-level-set，集合$M_f \cap V$是嵌入子流形，维数为$n$，其切空间为$\ker dF_x$。流形是局部连通的。因此每个$x \in \mathcal{T}$在$M_f \cap V$中有一个连通邻域，而这个邻域位于分支$\mathcal{T}$内。所以$\mathcal{T}$在$M_f$中是开的，并且是嵌入的。分支总是闭的。
:::

::: example ex:larn-pendulum-levels (单摆的等值集)
设$H = \frac12p^2 - \cos q$定义在柱面$T^*S^1$上。对于$-1 < E < 1$，等值集是一条闭曲线，即一次振动。对于$E > 1$，它有两个分支，分别是$p > 0$和$p < 0$的旋转。对于$E = 1$，它是连通的，并包含临界点$(\pi, 0)$。所以它不是正则分支。
:::

对于两个振子，若$\nu_1 = \nu_2 = 1$，则集合$M_f$是两个圆$p_i^2 + (q^i)^2 = 2f_i$的乘积。这是一个位于$\mathbb{R}^4$中的环面，处在一个球面上。图@fig:larn-level-set显示了它经投影到$\mathbb{R}^3$后的样子。

::: figure fig:larn-level-set {fig=c8-larn-level-set width=0.95}
两个振子的等值集$F_1 = \frac14$、$F_2 = \frac14$，经$\mathbb{R}^4$中单位球的球极投影显示在$\mathbb{R}^3$中。(a) 环面，以及经过一个点的$F_1$和$F_2$的两条闭轨道。(b) $H = F_1 + 2F_2$的一次运动，其频率为$1$和$2$。它在环面上闭合。
:::

## 可交换的向量场

::: proposition prop:larn-commuting (积分的向量场)
设$\mathcal{T}$是$M_f$的一个正则分量。

1. $X_{F_1}, \dots, X_{F_n}$的切向量场与$\mathcal{T}$相切，在每一点上它们构成其切空间的一个基。
2. $[X_{F_i}, X_{F_j}] = 0$ 在 $N$ 上对所有 $i, j$ 成立。
3. 如果$\mathcal{T}$是紧致的，则这些向量场限制到$\mathcal{T}$上是完备的，且它们的流可交换。
4. 在$\mathcal{T}$上，有$X_H = \sum_ia_iX_{F_i}$，其中常数为$a_1, \dots, a_n$。
:::

你将在@exr:larn-commuting中证明这一点。第三个论断需要在@thm:vff-compact-complete之后、@thm:vff-commuting-flows之前成立，因为第二个定理是关于完备向量场的。在整个$N$上，流不一定完备。对于$F_1 = H$，论断 4 中的常数为$1, 0, \dots, 0$。对于满足$H = \sum F_i$的振子，这些常数为$1, \dots, 1$。

::: pitfall pit:larn-constant-bracket (括号为常数还不够)
如果$\{F_i, F_j\}$是常数$c \ne 0$，则仍然有$[X_{F_i}, X_{F_j}] = -X_c = 0$，且流可交换。但是$F_i$沿$F_j$的流不是常数，所以$X_{F_j}$不与等值集相切。函数$q$和$p$在$\mathbb{R}^2$上就是一个例子：它们的流是平移，而等值集是点。
:::

::: check chk:larn-level-sets
1. 描述$F_1 = p_1$、$F_2 = p_2^2$在$T^*\mathbb{R}^2$上的水平集的组成部分。哪些是正则的？
2. 设 $H = \frac12p^2 + \frac14(q^2 - 1)^2$。水平 $H = E$ 有多少个组成部分？对于哪些 $E$，它们是正则的？
3. 为何一个紧致的正则分量若满足$F_1 = H$，则不能包含$H$的平衡点？
:::
