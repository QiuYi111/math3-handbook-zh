---
title: 等变映射
---

要比较两个表示，我们需要保持群作用的线性映射。

::: definition def:rgal-intertwining (等变映射)
设 $(V, \rho)$ 和 $(W, \sigma)$ 是 $G$ 在 $k$ 上的表示。**等变映射**是一个线性映射 $f: V \to W$，对所有 $g \in G$ 满足 $f\rho(g) = \sigma(g)f$。它们构成 $\operatorname{Hom}(V, W)$ 的子空间 $\operatorname{Hom}_G(V, W)$。如果等变映射是双射，则称 $V$ 和 $W$ 是**等价表示**，记作 $V \cong W$。
:::

::: lean def:rgal-intertwining
:::

在基下，两个$n$次矩阵表示$\rho$和$\sigma$等价，当且仅当存在一个可逆矩阵$P$，对所有$g$满足$\sigma(g) = P\rho(g)P^{-1}$。所以，三角形在@sec:rgal-opening中的两种矩阵形式是等价的。$1$次表示只有在彼此相等时才等价，因为$1 \times 1$矩阵可交换。例如，$C_3$的表示$g \mapsto \omega$和$g \mapsto \omega^2$（其中$\omega = e^{2\pi i/3}$）就不等价。

::: definition def:rgal-subrepresentation (子表示)
$(V, \rho)$的一个**子表示**是子空间$U$，对所有$g \in G$满足$\rho(g)U \subseteq U$。
:::

::: lean def:rgal-subrepresentation
:::

映射$\rho(g)$限制到$U$上，给出$G$在$U$上的一个表示。在带有$S_n$的置换作用的$k^n$中，由$(1, \dots, 1)$张成的直线和@sec:rgal-examples中的子空间$V_0$都是子表示。

::: proposition prop:rgal-kernel-image (核与像)
设$f: V \to W$是等变映射。则$\ker f$是$V$的子表示，$\operatorname{im} f$是$W$的子表示。如果$f$是双射，则$f^{-1}$也是等变映射。
:::

::: proof
如果$f(v) = 0$，那么$f(\rho(g)v) = \sigma(g)f(v) = 0$，所以$\rho(g)v \in \ker f$。如果$w = f(v)$，那么$\sigma(g)w = f(\rho(g)v)$在$\operatorname{im} f$中。如果$f$是双射，则$f^{-1}\sigma(g) = f^{-1}\sigma(g)ff^{-1} = f^{-1}f\rho(g)f^{-1} = \rho(g)f^{-1}$。
:::

::: lean prop:rgal-kernel-image
:::

## 不可约表示

::: definition def:rgal-irreducible (不可约表示)
表示$V$是**不可约表示**，如果$V \ne 0$，且它只有$0$和$V$这两个子表示。
:::

::: lean def:rgal-irreducible
:::

每个$1$次表示都是不可约的。$n \ge 2$的置换表示$k^n$不是不可约的，因为它保持$(1, \dots, 1)$张成的直线。三角形的平面是第一个需要论证的情形。

::: proposition prop:rgal-s3-irreducible (这个三角形不可约) {lean="none: the statement is a computation with the representation of S3 on the plane of the triangle, which is left to a later pass"}
$S_3$在三角形平面上的表示，在$\mathbb{R}$上和$\mathbb{C}$上都是不可约的。
:::

::: proof
除了$0$和整个平面，别的子表示是一条直线$L$，对所有$g$满足$\rho(g)L \subseteq L$，因此它由每个$\rho(g)$的特征向量张成。矩阵$s_1 = \operatorname{diag}(-1, 1)$的两个特征值是$-1$和$1$，所以它只有两条特征直线，分别由$e_1$和$e_2$张成；在$\mathbb{R}$上和$\mathbb{C}$上都是如此。但$re_1 = (-\tfrac{1}{2}, \tfrac{\sqrt{3}}{2})$不是$e_1$的倍数，$re_2 = (-\tfrac{\sqrt{3}}{2}, -\tfrac{1}{2})$也不是$e_2$的倍数。所以没有直线被$S_3$中所有元素保持。
:::

::: pitfall
不可约性取决于数域。旋转$r$（角度$90^\circ$）给出$C_4 = \langle r \rangle$在$\mathbb{R}^2$上的一个表示。它在$\mathbb{R}$上不可约，因为旋转$90^\circ$没有实特征向量。在$\mathbb{C}$上，同一矩阵有特征向量$(1, -i)$和$(1, i)$，特征值分别为$i$和$-i$，而$\mathbb{C}^2$是两个一维子空间之和。
:::

## 忠实表示

$\rho: G \to \mathrm{GL}(V)$的核是$G$的正规子群，由作用为恒等的元素组成。**忠实表示**是指$\ker \rho = \{1\}$成立的表示，这时$G$是一群矩阵。三角形的平面表示是忠实的，正则表示也是忠实的；但$S_n$的符号表示在$n \ge 3$时不忠实。$C_6$的表示$g^j \mapsto \zeta^{mj}$的核是$\{g^j : 6 \mid mj\}$。它忠实当且仅当$\zeta^{m}$的阶为$6$，即$m = 1$或$m = 5$（@fig:rgal-cyclic）。

::: check chk:rgal-intertwiners
1. 证明$f(x) = x_1 + \dots + x_n$是从$S_n$的置换表示$k^n$到平凡表示的等变映射，并求它的核。
2. 求$C_6$的表示$g^j \mapsto \zeta^{2j}$的核。
3. $D_4$在正方形平面上的表示，在$\mathbb{R}$上是否不可约？
:::
