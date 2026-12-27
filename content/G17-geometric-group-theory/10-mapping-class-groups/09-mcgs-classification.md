---
title: 三种映射类
---

如果我们反复应用一个映射类会怎样？在环面上，迹给出了答案（@fig:mcgs-classes）。

::: proposition prop:mcgs-torus-classes (环面的类) {lean="none: not in Mathlib"}
设$M \in \mathrm{SL}(2, \mathbb{Z})$的迹为$t$，且$M \neq \pm 1$。

1. 若$|t| < 2$，则$M$的阶为$3$、$4$或$6$，其中$t = -1, 0, 1$。
2. 若$|t| = 2$，则$\pm M$与$T_a^k$共轭，其中$k \neq 0$。因此$M$的阶为无穷，并保持一条斜率。
3. 若$|t| > 2$，则$M$的特征值为$\pm\lambda, \pm\frac1\lambda$，其符号为$t$，其中$\lambda = \frac12(|t| + \sqrt{t^2 - 4}) > 1$为无理数。任何幂$M^k$、$k \neq 0$均无法保持斜率。
:::

::: proof
根据凯莱-哈密顿定理，$M^2 = tM - 1$。

1. 对于$t = 0$我们得到$M^2 = -1$。对于$t = \mp 1$我们得到$M^2 \pm M + 1 = 0$，所以$M^3 = \pm 1$。
2. 其中一个矩阵$\pm M$的特征值为$1$，对应的特征向量为$v \in \mathbb{Z}^2$，其元素没有公因数。某些$N \in \mathrm{SL}(2, \mathbb{Z})$将$v$映射到$\binom10$，且$N(\pm M)N^{-1}$是一个行列式为$1$的矩阵，它保持$\binom10$不变。
3. 该公式解出$x^2 - |t|x + 1 = 0$。由于$(|t| - 1)^2 < t^2 - 4 < t^2$，根是无理数。若$M^k$保持斜率，则在$\mathbb{Z}^2$中存在特征向量，其特征值为$\pm1$。但它的特征值是$\pm\lambda^k$和$\pm\lambda^{-k}$。
:::

::: figure fig:mcgs-classes {fig=g17-mcgs-classes width=1.0}
单位正方形及其在三个矩阵下的像。(a) $T_aT_b$，迹为$1$，阶为$6$。(b) $T_a$，迹为$2$，保持斜率$\frac10$。(c) $T_aT_b^{-1}$，迹为$3$。它把一个虚线方向拉伸$2.618$倍，并把另一个方向缩小同样的倍数。
:::

在第三种情形下，该映射在特征向量方向上的坐标表示为$(x, y) \mapsto \pm(\lambda x, \lambda^{-1}y)$。在其他曲面上，我们必须允许少数例外点。

::: definition def:mcgs-pseudo-anosov (伪阿诺索夫映射类)
设$S$是闭曲面。$S$上的平坦结构由有限集$Q \subset S$以及从$S \setminus Q$到$\mathbb{R}^2$的坐标卡组成，这些坐标卡的坐标变换具有$v \mapsto \pm v + w$的形式。在$Q$中的点附近，角度为$k\pi$，其中$k \geq 3$；在标记点处，也允许$k = 1$或$k = 2$。一个**伪阿诺索夫映射类**中有一个同胚，它保持$Q$，并且在某个平坦结构的坐标卡中具有$(x, y) \mapsto \pm(\lambda x, \lambda^{-1}y) + w$的形式，其中$\lambda > 1$。数$\lambda$称为它的*伸缩因子*。
:::

所以，满足$|t| > 2$的矩阵是环面上的伪阿诺索夫类，命题中的$\lambda$就是其伸缩因子。

::: example ex:mcgs-four-points (带有四个标记点的球面)
$\mathbb{T}$上的映射$x \mapsto -x$固定满足$2x = 0$的四个点。商空间是带有四个标记点的球面，且$\mathbb{T}$在这些点之外覆盖它两次。设$\bar a$和$\bar b$分别为直线$v = \frac14$和$u = \frac14$的像。它们相交两次，且$i(\bar a, \bar b) = 2$。$\bar a$的原像是直线$v = \frac14$和$v = \frac34$。因此，扭动$T_{\bar a}$提升为关于两条平行曲线的两个扭动。这个提升具有$(u, v) \mapsto (u + \varphi(v), v)$的形式，其中$\varphi$为奇数，且$\varphi(v + 1) = \varphi(v) + 2$。将$\varphi(v)$沿一条线段移动到$2v$。路径上的所有映射都与$x \mapsto -x$可交换，并固定这四个点，因为$\varphi(0) = 0$和$\varphi(\frac12) = 1$。所以，$T_{\bar a}$由$T_a^2$诱导，同样地，$T_{\bar b}$由$T_b^2$诱导。因此，$T_{\bar a}T_{\bar b}^{-1}$由$T_a^2T_b^{-2} = \begin{pmatrix} 5 & 2 \\ 2 & 1 \end{pmatrix}$诱导。环面的坐标卡给出球面上的平坦结构，在四个标记点处的角度为$\pi$。因此该乘积是伪阿诺索夫映射类，其伸缩因子为$3 + 2\sqrt2 = 5.828$。
:::

映射类$f$称为*周期的*，若对某个$k \geq 1$有$f^k = 1$。它称为*可约的*，若存在一个非空有限集，其中的曲线两两不相交、都是本质曲线、彼此不同痕同伦，且$f$在痕同伦意义下置换它们。

::: theorem thm:mcgs-nielsen-thurston (尼尔森、瑟斯顿；提出) {lean="none: not in Mathlib"}
设$S$是闭曲面，且$\chi(S \setminus P) < 0$。$\operatorname{Mod}(S)$中的每一类都是周期的、可约的或伪阿诺索夫的。伪阿诺索夫类既不是周期类，也不是可约类。
:::

Thurston 以几何方法宣布了这个定理 [@thurston1988]。这些证明使用了我们目前没有的工具，例如在 $S$ 上的双曲结构空间 [@farbmargalit2012]。

::: check chk:mcgs-classification
1. $\begin{pmatrix} 3 & 2 \\ 4 & 3 \end{pmatrix}$属于哪一类？计算它的伸缩因子。
2. 设$a, b$是$S_2$上的不相交的本质曲线。$T_aT_b$属于哪一类？
:::
