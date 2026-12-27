---
title: 高斯定义
---

高斯不是从形状算子出发的。他把曲面区域$R$的法向量平移到单位球心，使法向量的端点填满球面上的区域$\mathbf{N}(R)$。他称这个区域的面积为$R$的总曲率，称某点处两个面积之比为曲率的度量。本节证明，他的度量等于$\lvert K \rvert$，且其符号来自定向。

## 高斯像的面积

::: lemma lem:gcv-normal-cross (法向导数的叉积)
在用法向量作为坐标图法向量的坐标图中，$\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$。
:::

::: proof
设$L$是平面$T_{\mathbf{p}}S$上的线性映射，其在正交基$\mathbf{e}_1$$\mathbf{e}_2$下的矩阵为$(l_{ij})$，则$L\mathbf{e}_1 \times L\mathbf{e}_2 = (l_{11}l_{22} - l_{21}l_{12})\,\mathbf{e}_1 \times \mathbf{e}_2 = \det L\;\mathbf{e}_1 \times \mathbf{e}_2$成立。式$L\mathbf{a} \times L\mathbf{b} = \det L\;\mathbf{a} \times \mathbf{b}$的两边关于$\mathbf{a}$$\mathbf{b}$都是双线性且反对称的，因此对所有$\mathbf{a}, \mathbf{b} \in T_{\mathbf{p}}S$成立。将$L = -W$$\mathbf{a} = \mathbf{x}_u$$\mathbf{b} = \mathbf{x}_v$代入该式。则得$L\mathbf{x}_u = \mathbf{N}_u$$L\mathbf{x}_v = \mathbf{N}_v$$\det(-W) = \det W = K$，这表明矩阵是$2 \times 2$型矩阵。
:::

::: lean lem:gcv-normal-cross
:::

单位球面$S^2$在点$\mathbf{y}$处的外法向量是$\mathbf{y}$，所以它在点$\mathbf{N}(\mathbf{p})$处的法向量是$\mathbf{N}(\mathbf{p})$。由引理，$\langle \mathbf{N}_u \times \mathbf{N}_v, \mathbf{N} \rangle = K\,\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$。因此在$K > 0$时，高斯映射保持定向；在$K < 0$时，反转定向。

::: theorem thm:gcv-area-ratio (高斯曲率作为面积之比)
设$\mathbf{x} \colon U \to S$为一个坐标图，设$\mathbf{p} = \mathbf{x}(u_0, v_0)$与$K(\mathbf{p}) \ne 0$，并设$Q_1, Q_2, \ldots$是$U$中的区域，包含$(u_0, v_0)$，且其直径趋于$0$。定义$R_n = \mathbf{x}(Q_n)$。那么当$n$充分大时，高斯映射在$R_n$上是一对一的，且
$$ \lim_{n \to \infty} \frac{A(\mathbf{N}(R_n))}{A(R_n)} = \lvert K(\mathbf{p}) \rvert . $$
:::

::: proof
微分$d\mathbf{N}_{\mathbf{p}} = -W_{\mathbf{p}}$的行列式为$K(\mathbf{p}) \ne 0$，因此它是同构。由@thm:rsf-inverse-function，$\mathbf{N}$是从$\mathbf{p}$的邻域$V$到$S^2$中一个开集上的微分同胚。取以$(u_0, v_0)$为中心的开圆盘$D$，使$\mathbf{x}(D) \subseteq V$成立。在$D$上，映射$\mathbf{y} = \mathbf{N} \circ \mathbf{x}$是一一的，且由引理有$\mathbf{y}_u \times \mathbf{y}_v = \mathbf{N}_u \times \mathbf{N}_v \ne \mathbf{0}$。由@prop:rsf-injective-regular，它是$S^2$上的一个坐标图。

当$n$充分大时，$Q_n \subseteq D$。对坐标图$\mathbf{y}$用@eq:ffm-area，再结合引理，有
$$ A(\mathbf{N}(R_n)) = \iint_{Q_n} \lVert \mathbf{N}_u \times \mathbf{N}_v \rVert \, du\,dv = \iint_{Q_n} \lvert K \rvert \, \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, du\,dv . $$
设$m_n$和$M_n$分别为$\lvert K \circ \mathbf{x} \rvert$在$Q_n$上的最小值和最大值。则$m_n A(R_n) \le A(\mathbf{N}(R_n)) \le M_n A(R_n)$。函数$\lvert K \circ \mathbf{x} \rvert$连续，且$Q_n$的直径趋于$0$，所以$m_n$和$M_n$趋于$\lvert K(\mathbf{p}) \rvert$。
:::

同样的计算表明，在$\mathbf{N}$是一一的区域上，总曲率$\iint_R K\,dA$等于$\mathbf{N}(R)$的面积并带符号：在$K > 0$处为正，在$K < 0$处为负。这就是高斯在《@gauss1827》第6条中给出的定义。@fig:gcv-area-ratio展示了环面上的两个小区域及其像。

::: figure fig:gcv-area-ratio {fig=g3-gcv-area-ratio width=1.0}
左图：环面上的两个小区域，其中$A = 2$、$R = 0.8$，一个在外侧一半，一个在内侧一半。右图：它们在高斯映射下的像，位于单位球面上。每个面积比与区域中心处$\lvert K \rvert$的偏差都在$3$%以内。外侧区域的像保持定向，内侧区域的像反转定向。
:::

## 总曲率作为面积

半径为$r$的球面取向外法向量时，其高斯映射为$\mathbf{p} \mapsto \mathbf{p}/r$，它把该球面一一映射到$S^2$上。因此，每个球面的总曲率等于$S^2$的面积，即$4\pi$。这与$K = 1/r^2$乘以面积$4\pi r^2$的结果一致。

在环面中，高斯映射$\mathbf{N}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$将外半部分一对一地映射到$S^2$，且不包含其两个极点。像的面积为$4\pi$，保持方向。内半部分被映射到同一集合，但方向相反。这解释了@prop:gcv-torus-total：环面以相反符号覆盖球面两次。

圆柱面或圆锥面映射到$S^2$上的一条曲线。该曲线的面积为$0$，且曲线上所有点都满足$K = 0$。一般地，当$K = 0$时，引理给出$\mathbf{N}_u \times \mathbf{N}_v = \mathbf{0}$。此时高斯映射不是局部微分同胚；在抛物线圆附近，如@fig:gmap-opening所示，高斯映射会把曲面折叠起来。

::: check chk:gcv-area-ratio
1. 一个半径为$2$的球面上的区域具有面积$0.1$。求其高斯像的面积。
2. 环面的外侧部分包含区域$0 \le v \le \pi/2$。求该区域的总曲率，并描述其高斯像。
:::
