---
title: 练习
---

::: exercise exr:mph-three-algebras {level=1}
环同态$\mathbb{Z} \to \mathbb{Q}$、$\mathbb{Z} \to \mathbb{Z}[1/2]$和$\mathbb{Z} \to \mathbb{Z}[x]/(2x)$中，哪些给出有限型态射？哪些给出有限态射，哪些给出准有限态射？
:::

::: exercise exr:mph-degree-two {level=1}
求$\mathbb{A}^1$在$\mathbb{F}_3$上次数为$2$的闭点。对每个闭点，给出$\mathbb{F}_9 = \mathbb{F}_3(i)$中$i^2 = -1$的两个共轭元素。
:::

::: exercise exr:mph-image-localization {level=1}
设$T$是环$A$的一个乘法子集。求$\operatorname{Spec} T^{-1}A \to \operatorname{Spec} A$的像。然后令$A = \mathbb{Z}$，设$T$为与$10$互素的整数集合。像是否可构造？
:::

::: exercise exr:mph-affine-source {level=1}
1. 设$f : X \to Y$为仿射态射，$Y$为仿射。证明$X$是仿射。
2. 设$X$是一个仿射方案，$U$是$X$的一个开集。证明$U$是仿射的，当且仅当包含映射$U \to X$是仿射态射。
3. 设$U$和$V$是仿射方案的仿射开集。证明$U \cap V$是仿射的。
:::

::: exercise exr:mph-generic-open {level=1}
设$X$为一个不可约方案，其一般点为$\eta$。证明$\eta$位于$X$中每一个非空开集中。设$f : X' \to X$为一个态射，且$\eta \in f(X')$成立。证明$f(X')$在$X$中是稠密的。逆命题成立吗？
:::

::: exercise exr:mph-closed-immersion-finite {level=2}
1. 证明闭浸入是有限的。
2. 设$f : X \to Y$为有限的，$Z$是$X$的一个闭子方案。证明$Z \to Y$是有限的。
3. 设$Y$连通，$U$为非空且非$Y$的开子集。证明包含映射$U \to Y$不是有限的。
:::

::: exercise exr:mph-bijective {level=2}
证明这些态射是有限的双射，但不是同构。

1. $\mathbb{A}^1_k \to \operatorname{Spec} k[x, y]/(y^2 - x^3)$带有$t \mapsto (t^2, t^3)$，对任意域$k$。
2. $\mathbb{A}^1_k \to \mathbb{A}^1_k$带有$t \mapsto t^p$，其中域$k$的特征为$p$。
:::

::: exercise exr:mph-quasi-compact-base-change {level=2}
1. 设$f : X \to S$是准紧的，$S' \to S$是一个态射。证明$X_{S'} \to S'$是准紧的。
2. 证明准分离态射在基变换和复合下保持。
:::

::: exercise exr:mph-pairwise-products {level=2}
设$k$为一个域。求$\mathbb{A}^3_k \to \mathbb{A}^3_k$、$(x, y, z) \mapsto (xy, xz, yz)$的像。它是否是局部闭集？
:::

::: exercise exr:mph-integral-not-finite-type {level=2}
1. 设$L$是$\mathbb{Q}$上由所有素数的平方根生成的域。证明$\operatorname{Spec} L \to \operatorname{Spec}\mathbb{Q}$是整的，但不是有限型的。
2. 设$k$为一个域，$R$是环$k[x^{1/2^n}]$的并集，其中$n \ge 0$。证明$\operatorname{Spec} R \to \operatorname{Spec} k[x]$是整的。证明它在$x = 0$上的纤维是一个点，且该纤维的环不是诺特环。
:::

::: exercise exr:mph-normal-double-cover {level=2}
设$k$为一个域，其中含$2 \ne 0$，设$g \in k[x]$为在$k[x]$中不是平方的多项式，且$A = k[x, y]/(y^2 - g)$。

1. 证明$A$是一个整环，其分式域以$k(x)$为基具有基$1, y$。
2. 证明$A$是整闭的，当且仅当没有非零常数多项式$q$的平方$q^2$整除$g$。
3. 推出尖点$y^2 = x^3$不是正规的，且其环没有唯一分解。圆$x^2 + y^2 = 1$是正规的吗？
:::

::: exercise exr:mph-count-images {level=2 compute=true}
设$h : \mathbb{A}^2 \to \mathbb{A}^2$为$(x, y) \mapsto (xy, x^2y + x)$，目标上的坐标为$u, v$。

1. 编写一个程序，对$p \le 13$找出满足$x, y \in \mathbb{F}_p$的二元组$h(x, y)$组成的集合。
2. 求该像，将其表示为有限个局部闭集的并，用@alg:mph-image。与第1部分中的二元组比较，并求出二元组个数的公式。
3. 对$(x, y) \mapsto (x^2, xy)$且$p$为奇数时做同样的计算。为什么这些数不一致？
:::

::: exercise exr:mph-lean {level=2 lean=true}
在Lean中陈述并证明@prop:mph-finite-local的第3部分：方案的一个态射是有限的，当且仅当它是整的且局部有限型的。局部一词没有影响，因为整态射是仿射的，从而准紧。
:::

::: lean exr:mph-lean
:::

::: exercise exr:mph-normal-not-geometric {level=3}
设$k$是一个特征为$p$的域，$a \in k$是某个不是$p$次幂的元素。设$K = k(\alpha)$且$\alpha^p = a$。

1. 设$p$为奇数，且$X = \operatorname{Spec} k[x, y]/(y^2 - x^p + a)$。证明$X$是正规的，且$X_K$是整的但不正规。
2. 设$p = 2$且$X = \operatorname{Spec} k[x, y]/(x^2 - y^3 - a)$。证明同样结论。
:::

::: exercise exr:mph-specialization {level=3}
方案$X$的子集$C$在特化下是*稳定的*，如果$\overline{\{x\}} \subseteq C$对每个$x \in C$成立。

1. 设$X$为诺特方案，$C$为可构造的且在特化下稳定。证明$C$是闭的。
2. 设$f : X \to Y$为有限型态射，其中$Y$为诺特方案。证明$f(X)$是闭的，当且仅当它在特化下稳定。
3. 对每个域$k$，找出$\mathbb{A}^1_k$的一个在特化下稳定但不闭的子集。
:::

::: exercise exr:mph-dimension-closed-point {level=3}
设 $X = \operatorname{Spec}\mathbb{Z}_{(p)}[x]$。

1. 证明$\dim X = 2$，且$x_0 = (px - 1)$是$X$的一个闭点，满足$\dim\mathcal{O}_{X,x_0} = 1$。
2. 找出一个闭点 $x_1$ 和 $\dim\mathcal{O}_{X,x_1} = 2$。
3. 证明闭集 $Z = \{x_0\}$ 和 $Z = \{x_1\}$ 会导致 $\dim Z + \operatorname{codim}(Z, X)$ 的不同取值。@prop:mph-dimension 中哪一个假设不成立？
:::

::: exercise exr:mph-finitely-many-points {level=3}
设$X$是定义在$\mathbb{Z}$上的有限型方案，$q$为素数幂。

1. 证明$X$中仅有有限多个闭点，其剩余域含有$q$个元素。
2. 设$X$是$\mathbb{A}^m_{\mathbb{Z}}$的闭子方案，且$q = p^n$。证明这样的子方案至多有$q^m/n$个。
3. 对于$X = \mathbb{A}^1_{\mathbb{Z}}$求$q = 2, 3, 4, 5, 7, 8, 9$的数值。
:::

::: exercise exr:mph-ax {level=4 source=ax1969}
设$k$是一个代数闭域，$X$是$k$上的有限型方案，$f : X \to X$是一个单射的$k$-态射。证明$f$是满射。

1. 证明$X$和$f$来自一个小环。存在一个在$\mathbb{Z}$上有限生成的子环$A \subseteq k$，一个在$A$上的有限型方案$X_0$，以及一个$A$-态射$f_0 : X_0 \to X_0$。对$k$的基变更得到$X$和$f$。
2. 设$k$是$\mathbb{F}_p$的代数闭包。使用取值于$\mathbb{F}_{q^n}$的有限点集。
3. 一般地，设$E$为$f_0$与自身的纤维积，$C \subseteq E$为对角线$X_0 \to E$的像的补集。证明$C$是可构造的，且在$\operatorname{Spec} A$的一般点上没有点。
4. 假设$f$不是满射。找出$\operatorname{Spec} A$的一个闭点$s$，使得$f_0$在$s$上的纤维与第2部分矛盾。

每个满射$k$-态射$X \to X$是否是单射？
:::

## 讨论

1. “多项式映射的像由方程和不等式给出。”用映射$(x, y) \mapsto (x, xy)$向朋友解释这句话。它对实数在哪里不成立？
2. 有限态射、准有限态射和纤维无限多的态射：描述当底空间中的点移动时，纤维中的点可能发生什么。
3. 从方程$\mathbb{Z}$在特征$0$下的解中，你能了解到关于它的什么？又不能了解到什么？

项目：在$\mathbb{Z}[x, y]$中选三个多项式。在小于$20$的素数上，数出次数为$1$、$2$和$3$的闭点数。把这些数与直线的情况比较，并描述区别。
