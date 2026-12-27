---
title: 练习
---

::: exercise exr:fpr-quadratic-fibres {level=1}
求$\operatorname{Spec}\mathbb{Z}[x]/(x^2 - 3)$在$2$、$3$、$5$、$11$和$13$处的纤维。给出各点、它们的剩余域和重数。
:::

::: exercise exr:fpr-characteristics {level=1}
证明$\operatorname{Spec}\mathbb{Q} \times_{\mathbb{Z}} \operatorname{Spec}\mathbb{F}_p = \varnothing$，一次使用点，一次使用环。
:::

::: exercise exr:fpr-basic-intersection {level=1}
设 $X = \operatorname{Spec} A$ 和 $f, g \in A$。从张量积中求得 $D(f) \times_X D(g)$，并与 $D(f) \cap D(g)$ 比较。
:::

::: exercise exr:fpr-gaussian-field {level=1}
$\operatorname{Spec}\mathbb{C} \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{Q}(i)$有多少个点？求它们的剩余域。
:::

::: exercise exr:fpr-sum-ideals {level=2}
1. 设$Z = \operatorname{Spec} A/I$和$Z' = \operatorname{Spec} A/J$在$X = \operatorname{Spec} A$中。证明$Z \times_X Z' = \operatorname{Spec} A/(I + J)$。
2. 理想$I \cap J$定义了一个闭子方案，即$Z$与$Z'$的*并集*。证明它是$Z \sqcup Z' \to X$的方案论像。
3. 在$\mathbb{A}^2_k$中，设$L_1$、$L_2$和$D$为直线$x = 0$、$y = 0$和$x = y$。比较$D$与$L_1$和$L_2$的并集的交集，以及$D \cap L_1$和$D \cap L_2$的并集。
:::

::: exercise exr:fpr-graph {level=2}
设$u, v : X \to Y$为$S$-态射。

1. 证明$u$的图是沿$u \times \mathrm{id}_Y : X \times_S Y \to Y \times_S Y$对对角线$\Delta_Y : Y \to Y \times_S Y$做基变换得到的。
2. 设$E$是沿$(u, v) : X \to Y \times_S Y$对$\Delta_Y$做基变换得到的。证明：态射$h : T \to X$经过$E$分解，当且仅当$u \circ h = v \circ h$。
3. 设$Y$和$S$为仿射概形。证明$E$是$X$的一个闭子概形。给出一个例子，其中$Y$是带两个原点的直线，此时$E$不是闭的。
:::

::: exercise exr:fpr-pasting {level=2}
使用 @prop:lim-pasting。

1. 设$S' \to S$是把$s'$映到$s$的态射，设$X$是$S$-方案。证明$(X_{S'})_{s'} = X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(s')$。
2. 描述$X \times_S Y \to Y$在$y \in Y$处的纤维。
3. 一个态射的性质在基变换和复合下保持不变。证明对于具有该性质的$S$-态射$u : X \to X'$和$v : Y \to Y'$，$u \times v$也具有该性质。
:::

::: exercise exr:fpr-chart-of-blowup {level=2}
设$k$为一个域，$f : \mathbb{A}^2_k \to \mathbb{A}^2_k$是态射$(x, y) \mapsto (x, xy)$。设$P$是目标空间中的一个点，无论是否闭点，坐标为$a, b \in \kappa(P)$。求$P$处的纤维。$f$的像是什么？它是开集、闭集，还是两者都不是？
:::

::: exercise exr:fpr-surjective {level=2}
1. 证明：一个满射态射的基变换仍是满射。
2. 设$S' \to S$是满射，且设$X_{S'} \to S'$是满射。证明$X \to S$是满射。
3. 找出一个这样的态射：它在点上双射；做基变换后，得到一个非空方案，并且其所有纤维都有两个点。
:::

::: exercise exr:fpr-universally-injective {level=3}
态射$f : X \to S$称为*普遍单射*，如果$f$的每次基变换都是单射。

1. 证明$\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}$是单射，但不是普遍单射。
2. 证明下列条件等价。(a) $f$是普遍单射。(b) 对每个域$K$，映射$X(K) \to S(K)$是单射。(c) $f$是单射；且对每个$x \in X$和$a \in \kappa(x)$，存在$n \ge 0$使$a^{q^n} \in \kappa(f(x))$。这里，如果$\kappa(x)$的特征为正，则$q$是该特征，否则$q = 1$。
:::

::: exercise exr:fpr-dvr-ideal {level=3}
设$R$为一个离散赋值环，其分式域为$K$。设$X = \operatorname{Spec} R$，其一般点为$\eta$，闭点为$x$。

1. 证明$\mathcal{I}(X) = 0$、$\mathcal{I}(\{\eta\}) = K$和$\mathcal{I}(\varnothing) = 0$在$\mathcal{O}_X$中定义了一个理想层。
2. 求$\mathcal{O}_X/\mathcal{I}$的茎，以及它们不$0$的点构成的集合$Z$。证明$Z$加上该层的限制不是一种方案。
3. 找出在$X$上所有理想层，这些理想层是闭浸入$i : Z \to X$对应的$\mathcal{O}_X \to i_*\mathcal{O}_Z$的核。
:::

::: exercise exr:fpr-separable {level=3}
设$K$是$k$的有限扩张域。证明$K \otimes_k \overline{k}$是约化的，当且仅当$K$在$k$上可分。证明$\operatorname{Spec}(K \otimes_k \overline{k})$的点数等于可分次数$[K : k]_s$。当$k = \mathbb{F}_p(t)$且$K = k(t^{1/p})$时，环是什么？
:::

::: exercise exr:fpr-rational-connected {level=3}
设$X$是域$k$上的连通方案，且有一个$k$-有理点$x_0$。证明$X$是几何连通的。先证明：对$k$的每个扩张域$K$，$X_K \to X$是开映射；如果$K$在$k$上代数，则它是闭映射。
:::

::: exercise exr:fpr-circle-line {level=3}
设$C$是$\mathbb{Q}$上的圆$x^2 + y^2 = 1$。

1. 使用@eq:fpr-circle-lines证明：$C$同构于$\mathbb{P}^1_{\mathbb{Q}}$去掉一个闭点，该闭点的剩余域为$\mathbb{Q}(i)$。
2. 证明$C$不同构于$\mathbb{A}^1_{\mathbb{Q}}$的某个开子方案，但$C_{\mathbb{Q}(i)}$同构于$\mathbb{A}^1_{\mathbb{Q}(i)}$的某个开子方案。
:::

::: exercise exr:fpr-thickenings {level=3}
设$k$为一个域，$T = \bigsqcup_{n \ge 1}\operatorname{Spec} k[x]/(x^n)$，且$g : T \to \mathbb{A}^1_k$是在每片上都是闭浸入的态射。证明$\mathbb{A}^1_k$是$\mathbb{A}^1_k$中唯一一个$g$经过它分解的闭子方案。$g(T)$的闭包是什么？@prop:fpr-image的证明在哪里不成立？
:::

::: exercise exr:fpr-field-dimension {level=4 source=sharp1977}
设$K$和$L$是$k$的扩张域，超越次数分别为$m$和$n$，有限或无限。证明$\dim(K \otimes_k L) = \min(m, n)$；当$m$和$n$无限时，维数为$\infty$。与$\mathbb{A}^1_k \times_k \mathbb{A}^1_k$的维数，以及它在一对一般点上的点的维数作比较。
:::

::: exercise exr:fpr-frequencies {level=2 compute=true}
对$f = x^3 - x - 1$和所有除$23$外的素数$p < 1000$，使用@alg:fpr-fibre。三种纤维形状各出现多频繁？把这些频率与群$S_3$中三种循环类型的个数作比较。
:::

::: exercise exr:fpr-lean {level=2 lean=true}
陈述并证明@lem:fpr-affine（在Lean中）。Mathlib已知张量积是交换环的余极限。
:::

::: lean exr:fpr-lean
:::

## 谈谈它

1. 向朋友解释：为什么两条直线的乘积会含有不是数对的点？请用一对超越数。
2. “模$4$的解的个数”和“$2$上的纤维”都来自圆$C$。它们各自知道哪些对方不知道的信息？
3. 在$\mathbb{R}$上的平面中，两个圆心不同的圆可能相交于两点、相切或彼此不相交。作为概形，它们的交有什么不同？又有什么共同之处？

项目：在小于$100$的素数上，为三个次数为$4$的多项式画出$\operatorname{Spec}\mathbb{Z}[x]/(f)$的纤维。找出纤维不约化的素数，并把它们与判别式作比较。
