---
title: 双曲集
---

双曲不动点有一个稳定方向和一个不稳定方向（@def:hgr-hyperbolic-fixed-point）。在$\Lambda$的每一点处，马蹄形都有这样的方向，而且各点处都相同：导数把竖直向量压缩为原来的$3$，把水平向量拉伸为原来的$3$。本节对不变集把这一思想讲清楚，给出用锥来检验的方法，并将其应用于马蹄形和猫映射。

## 定义

设$f$是从开集$U \subset \mathbb{R}^n$到开集的微分同胚，或是在环面$T^2$上的微分同胚，其导数是某提升（@def:sst-cat-map）的导数。记$Df^n(p)$为$f^n$在$p$处的导数，对所有$n \in \mathbb{Z}$成立，因此$Df^{-n}(p)$是$f^{-n}$在$p$处的导数。

::: definition def:hors-hyperbolic-set (双曲集)
一个紧集 $\Lambda \subset U$ 伴有 $f(\Lambda) = \Lambda$ 是一个 **双曲集** $f$，如果存在常数 $C \ge 1$ 和 $0 < \lambda < 1$，且对每个 $p \in \Lambda$，存在一个分解 $\mathbb{R}^n = E^s_p \oplus E^u_p$ 使得
1. $Df(p) E^s_p = E^s_{f(p)}$ 和 $Df(p) E^u_p = E^u_{f(p)}$，
2. $\lVert Df^n(p) v \rVert \le C \lambda^n \lVert v \rVert$对于$v \in E^s_p$和$n \ge 0$，
3. $\lVert Df^{-n}(p) v \rVert \le C \lambda^n \lVert v \rVert$对于$v \in E^u_p$和$n \ge 0$。
:::

由@thm:hgr-adapted-norm，双曲不动点$p$构成一个双曲集$\{ p \}$；映射的双曲周期点的轨道也同样构成双曲集（@def:hgr-hyperbolic-fixed-point）。常数$C$依赖于范数；该条件不依赖于范数，因为$\mathbb{R}^n$上的所有范数都等价。

对于马蹄形，$\Lambda$在每一点处的导数是以$\pm 3$和$\pm \frac13$为元素的对角矩阵。在第9.1节的光滑弯曲下，$f$是微分同胚，在$\Lambda$附近由@eq:hors-map的仿射公式在$V_0$和$V_1$的邻域上给出。因此$\Lambda$是双曲集，其中$E^u_p$是水平方向，$E^s_p$是竖直方向，$C = 1$，$\lambda = \frac13$。

::: theorem thm:hors-hyperbolic (双曲集的分解)
设$\Lambda$是$f$的双曲集。
1. 对每个$p \in \Lambda$，$E^s_p$是使$Df^n(p) v$在$n \to \infty$时保持有界的向量$v$的集合，$E^u_p$是使$Df^{-n}(p) v$保持有界的向量的集合。特别地，这个分解是唯一的。
2. 子空间$E^s_p$和$E^u_p$连续地依赖于$p \in \Lambda$。
3. 存在常数$K$，使得当$v = v_s + v_u$，且$v_s \in E^s_p$、$v_u \in E^u_p$、$p \in \Lambda$时，有$\lVert v_s \rVert \le K \lVert v \rVert$和$\lVert v_u \rVert \le K \lVert v \rVert$。
:::

::: proof
1. 写出$v = v_s + v_u$。然后写出$Df^n(p) v_s \to 0$。向量$u_n = Df^n(p) v_u$位于$E^u_{f^n(p)}$和$Df^{-n}(f^n(p)) u_n = v_u$中，因此$\lVert u_n \rVert \ge C^{-1} \lambda^{-n} \lVert v_u \rVert$。所以$Df^n(p) v$有界当且仅当$v_u = 0$。关于$E^u_p$的结论与$f^{-1}$相同。

2. 用正交投影到两个子空间上的差的范数来度量两个子空间之间的距离；则每个维度的子空间构成一个紧致空间。令$p_k \to p$在$\Lambda$中。经过选取子列后，$E^s_{p_k}$的维数为常数$d$，且$E^s_{p_k}$收敛到一个维数为$d$的子空间$E$。每个$v \in E$是向量序列$v_k \in E^s_{p_k}$的极限，且对固定的$m \ge 0$
$$ \lVert Df^m(p) v \rVert = \lim_k \lVert Df^m(p_k) v_k \rVert \le C \lambda^m \lVert v \rVert , $$
因为$Df^m$连续。由第1部分，$E \subset E^s_p$。同理，$E^u_{p_k}$在$E^u_p$内有一个极限$E'$，其维数为$n - d$。由于$\dim E^s_p + \dim E^u_p = n$，两个包含关系都是等式。每个子列都有一个子列具有这些极限，所以$E^s_{p_k} \to E^s_p$和$E^u_{p_k} \to E^u_p$。

3. 设$P_p$是沿$E^u_p$到$E^s_p$上的投影。取$E^s_{p_k}$和$E^u_{p_k}$的基，使它们分别收敛到$E^s_p$和$E^u_p$的基。以这些基向量为列的矩阵收敛到一个可逆矩阵，所以它的逆矩阵也收敛，从而$P_{p_k} \to P_p$。因此$p \mapsto \lVert P_p \rVert$在紧集$\Lambda$上连续，且以$K_0$为界。取$K = K_0 + 1$，这是可行的，因为$v_u = v - P_p v$。
:::

第三部分指出，$E^s_p$与$E^u_p$之间的夹角远离$0$。否则，两个几乎相等的方向可能携带导数处理方式相反的向量。

## 锥检验

分裂很难直接找到，但不变锥（@def:stm-cone）往往容易检验。在平面上，使用范数$\lVert v \rVert = \max(\lvert v_1 \rvert, \lvert v_2 \rvert)$，取锥$C^u = \{ \lvert v_2 \rvert \le \lvert v_1 \rvert \}$和$C^s = \{ \lvert v_1 \rvert \le \lvert v_2 \rvert \}$。

::: proposition prop:hors-cones (锥检验)
设$\Lambda \subset U \subset \mathbb{R}^2$是紧集，满足$f(\Lambda) = \Lambda$，并设$\mu > 1$。假设对每个$p \in \Lambda$：

- （U）如果$v \in C^u$且$w = Df(p) v$，则$w \in C^u$且$\lvert w_1 \rvert \ge \mu \lvert v_1 \rvert$；
- (S) 如果$v \in C^s$且$w = Df^{-1}(p) v$，则$w \in C^s$且$\lvert w_2 \rvert \ge \mu \lvert v_2 \rvert$。

那么$\Lambda$是双曲集，在最大范数下取$C = 1$和$\lambda = 1/\mu$，且$E^u_p \subset C^u$，$E^s_p \subset C^s$。
:::

::: proof
对$p \in \Lambda$和$n \ge 0$，记$K_n(p) = Df^n(f^{-n}(p))\, C^u$。在$f^{-n-1}(p)$处的条件 (U) 给出$K_{n+1}(p) \subset K_n(p)$和$K_0(p) = C^u$。每个$K_n(p)$都是$0$处直线的闭并集，$C^u$中的每条这样的直线与直线$\{ v_1 = 1 \}$交于一点。因此集合$K_n(p) \cap \{ v_1 = 1 \}$是紧的、非空且嵌套的，所以$E^u_p = \bigcap_n K_n(p)$包含一条直线。

设$v \in E^u_p$。对每个$n$，向量$Df^{-n}(p) v$属于$C^u$，把 (U) 用$n$次得到$\lvert v_1 \rvert \ge \mu^n \lvert (Df^{-n}(p) v)_1 \rvert$。在$C^u$中，范数就是第一个坐标，所以
$$ \lVert Df^{-n}(p) v \rVert \le \mu^{-n} \lVert v \rVert \qquad (v \in E^u_p , \ n \ge 0) . $$ {#eq:hors-cone-bound}
如果$E^u_p$含有两个线性无关的向量@eq:hors-cone-bound，线性性会给出$Df^{-n}(p) w \to 0$，对所有$w \in \mathbb{R}^2$成立，特别对$e_2 = (0, 1)$成立。但$e_2 \in C^s$，而 (S) 给出$\lVert Df^{-n}(p) e_2 \rVert \ge \mu^n$。所以$E^u_p$是一条直线。由于$Df(p) K_n(p) = K_{n+1}(f(p))$，且$Df(p)$是双射，故$Df(p) E^u_p = E^u_{f(p)}$。

把$f^{-1}$换成它的逆，用 (S) 和$C^s$做同样的论证，可得一条直线$E^s_p \subset C^s$，满足$Df(p) E^s_p = E^s_{f(p)}$和$\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$，对所有$v \in E^s_p$成立（@exr:hors-cones）。这两条直线不同，因为若一个向量同时属于它们，它在$Df^{-n}(p)$下会既缩小又增大。所以$\mathbb{R}^2 = E^s_p \oplus E^u_p$。
:::

马蹄形通过检验，取$\mu = 3$。第9.5节把该检验用于埃农映射，它的导数逐点变化，无法写出分解。

## 阿诺索夫微分同胚

::: definition def:hors-anosov (阿诺索夫微分同胚)
环面$T^2$上或其任一紧流形上的微分同胚$f$，如果整个空间都是$f$的双曲集，就称为 **阿诺索夫微分同胚**。
:::

::: proposition prop:hors-cat-anosov (猫映射是阿诺索夫微分同胚)
猫映射是$T^2$上的阿诺索夫微分同胚。在欧几里得范数下，可以取$C = 1$和$\lambda = (3 - \sqrt5)/2 = 0.382$，其中$E^u_p$和$E^s_p$是$A$在每一点$p$处的特征直线。
:::

::: proof
猫映射的导数在每一点都是$A$。设$S = (\sqrt5 - 1)/2 = 0.618$，则$S^2 + S = 1$。于是$e_u = (1, S)$满足$A e_u = (2 + S, 1 + S) = \lambda^{-1} e_u$，因为$\lambda^{-1} = 2 + S$且$(2 + S) S = 1 + S$。向量$e_s = (1, -1/S)$同样满足$A e_s = \lambda e_s$。对所有$p$，取$E^u_p = \mathbb{R} e_u$和$E^s_p = \mathbb{R} e_s$。它们是不变子空间，$A$把$E^s_p$中的向量乘以$\lambda$，$A^{-1}$把$E^u_p$中的向量乘以$\lambda$，因此取$C = 1$时条件成立。
:::

矩阵 $A$ 是对称的，因此 $e_u$ 和 $e_s$ 是正交的，如 @fig:hors-cat 的 (a) 图所示。(b) 图展示了 @prop:hors-cones 的圆锥机制：$A$ 将象限 $\{ v_1, v_2 \ge 0 \}$ 映射到位于 $(2, 1)$ 与 $(1, 1)$ 之间的圆锥上，而 $A^2$ 将其映射到位于 $(5, 3)$ 与 $(3, 2)$ 之间的圆锥上。这些嵌套的圆锥最终收缩到 $e_u$ 这条线上，其斜率 $S$ 介于斜率 $\frac35$ 和 $\frac23$ 之间。

::: figure fig:hors-cat {fig=n10-hors-cat panels=2 width=1.0}
猫映射是阿诺索夫微分同胚。(a) 环面上各点处的不稳定方向$e_u$和稳定方向$e_s$；它们在每一点都相同。(b) 象限$C$及其像$AC$和$A^2 C$，它们收缩到不稳定直线上，该直线用虚线表示。
:::

阿诺索夫证明了每个阿诺索夫微分同胚都是结构稳定的 [@anosov1967]。对猫映射，这就是@thm:sst-cat-map，其证明只用到$A$的双曲性。一般情形的证明见 [@katok1995, 第18章]。第9.4节说明当双曲集不是整个空间时还剩下什么结论。

::: check chk:hors-hyperbolic-sets
1. 验证$\{ (0, 0) \}$是马蹄的双曲集，并给出$E^s$、$E^u$、$C$和$\lambda$。
2. 线性映射$(x, y) \mapsto (2x, y)$使线段$\{ 0 \} \times [0, 1]$上的每一点保持不变。这条线段是双曲集吗？哪个条件不成立？
3. 证明$A$把$(2, 1)$与$(1, 1)$之间的锥映射到$(5, 3)$与$(3, 2)$之间的锥。
:::
