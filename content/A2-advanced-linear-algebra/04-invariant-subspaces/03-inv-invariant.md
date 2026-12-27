---
title: 不变子空间
---

从现在开始，$T$是作用在$V$上的算子：从$V$到$V$的线性映射。一个特征向量张成一条直线，该直线在$T$的作用下映射到自身。本节研究所有具有这一性质的子空间。

::: definition def:inv-invariant-subspace (不变子空间)
$V$的子空间$U$是$T$的**不变子空间**，或称在$T$下不变，是指对每个$U$中的$u$，$Tu$都属于$U$。
:::

::: lean def:inv-invariant-subspace
:::

::: example ex:inv-first-invariant (一些例子)
1. 子空间$\{0\}$和$V$在每个算子作用下保持不变。
2. 核$\ker T$是不变的：对于$\ker T$中的$u$，有$Tu = 0$，它在$\ker T$中。
3. 像$\operatorname{im} T$是不变的：无论$u$是什么，每个$Tu$都在$\operatorname{im} T$中。
4. 每个特征子空间$E_\lambda$都是不变的：对于$E_\lambda$中的$u$，有$Tu = \lambda u$，它在$E_\lambda$中。
5. 在开头的例子中，平面$z = 0$在$A$下不变，而$e_3$张成的直线则不是。
:::

要证明一个子空间$U = \operatorname{span}(u_1, \dots, u_m)$是不变的，只需证明每个$Tu_i$都在$U$中。那么$T(c_1 u_1 + \dots + c_m u_m) = c_1 Tu_1 + \dots + c_m Tu_m$也在$U$中。

::: proposition prop:inv-eigen-line (不变直线)
设 $v \neq 0$。直线 $\operatorname{span}(v)$ 在 $T$ 作用下不变，当且仅当 $v$ 是 $T$ 的特征向量。
:::

::: proof
这条直线不变，当且仅当$Tv$在$\operatorname{span}(v)$中，即对某个标量$\lambda$有$Tv = \lambda v$。
:::

::: lean prop:inv-eigen-line
:::

一个不是特征向量的向量$v$会离开其所在直线。每个包含$v$的不变子空间也包含$Tv$，进而包含$T^2 v$，以此类推。下一个命题找出这样的最小子空间。

::: proposition prop:inv-smallest-invariant (向量的不变子空间) {lean="none: this library has not stated it yet: the proof needs the first index d of a linear dependence among the vectors T to the j of v"}
设$V$是有限维的，设$v \neq 0$，并设$d$是使$T^d v$属于$\operatorname{span}(v, Tv, \dots, T^{d-1} v)$的最小下标。那么$U = \operatorname{span}(v, Tv, \dots, T^{d-1} v)$在$T$下不变，维数为$d$，并且它包含在$T$的每个包含$v$的不变子空间中。
:::

::: proof
下标$d$存在，因为$V$中不可能有长度超过$\dim V$的线性无关组。由$d$的选择，向量$v, \dots, T^{d-1} v$线性无关（A1，@prop:add-vector），所以$\dim U = d$。算子$T$把$T^i v$映到$T^{i+1} v$。当$i < d - 1$时，它是张成$U$的向量之一；当$i = d - 1$时，由$d$的选择，它在$U$中。所以$U$不变。若$W$不变且包含$v$，则由归纳法，它包含每个$T^i v$，从而包含$U$。
:::

第七章称$U$为$v$的循环子空间，并从这类子空间构建有理标准形。对于一个特征向量，$d = 1$与$U$构成其直线。

::: definition def:inv-restriction (限制)
设$U$在$T$下不变。$T$在$U$上的**限制**是算子$T|_U \colon U \to U$，定义为$T|_U(u) = Tu$。
:::

::: lean def:inv-restriction
:::

这个限制是线性的，因为$T$是线性的；它是$U$上的算子，因为$U$不变。它的特征向量，就是$T$的位于$U$中的特征向量。在开头的例子中，$A$限制在平面$z = 0$上，在基$e_1, e_2$下的矩阵是$\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$。

::: example ex:inv-rotations (旋转)
1. 设$R$是将$\mathbb{R}^2$旋转角度$\theta$的旋转，该角度不是$\pi$的倍数。它使每个非零向量偏离其所在的直线，因此它没有特征向量，也没有不变直线。它唯一的不变子空间是$\{0\}$和$\mathbb{R}^2$。
2. 设$R$是$\mathbb{R}^3$关于过单位向量$a$的直线$L$、旋转角度为$\theta$的旋转。则$L$保持不变，且$R|_L$是恒等变换。平面$L^\perp$保持不变，因为$R$保持与$a$的直角关系，且$R|_{L^\perp}$是平面绕$\theta$的旋转。@fig:inv-rotation-invariant同时展示了这两种情况。这两者是除$\{0\}$和$\mathbb{R}^3$（@exr:inv-rotation）之外唯一的不变子空间。
:::

::: figure fig:inv-rotation-invariant {fig=a2-inv-rotation-invariant width=0.6}
$\mathbb{R}^3$绕轴$L$的旋转。每个$L$中的向量都保持不变，而平面$L^\perp$在自身内转动：$x$转到$Rx$，仍在同一平面内。
:::

::: example ex:inv-derivative (导数)
设$D$是空间$\mathcal{P}_n$上次数不超过$n$的多项式上的导数。次数不超过$k$的多项式的导数次数不超过$k - 1$。因此，每个$\mathcal{P}_k$满足$k \leq n$都关于$D$不变，这些子空间构成一个链$\mathcal{P}_0 \subset \mathcal{P}_1 \subset \dots \subset \mathcal{P}_n$。由@exr:inv-derivative可知，它们与$\{0\}$都是所有的不变子空间。对于$v = x^n$，空间@prop:inv-smallest-invariant的子空间就是整个$\mathcal{P}_n$，且满足$d = n + 1$。
:::

::: example ex:inv-shift (平移)
设$S$是$F^n$上的移位$S(x_1, x_2, \dots, x_n) = (0, x_1, \dots, x_{n-1})$。前$j$个分量为$0$的向量构成不变子空间，因为$j = 0, \dots, n$：移位把零向右移，并新增一个。唯一的特征值是$0$，其特征向量只有$e_n$的倍数。
:::

::: proposition prop:inv-sum-intersection (和与交集)
若$U$和$W$在$T$下不变，则$U + W$和$U \cap W$在$T$下不变。在$T$下不变的子空间，对每个标量$\lambda$也在$T - \lambda I$下不变，并且在$T^2$下不变。
:::

::: proof
$T(u + w) = Tu + Tw$在$U + W$中。如果$v$在$U$中且在$W$中，那么$Tv$在两者之中。对于$u$在$U$的情况，$(T - \lambda I)u = Tu - \lambda u$在$U$中，且$T^2 u = T(Tu)$在$U$中。
:::

::: lean prop:inv-sum-intersection
:::

::: pitfall pit:inv-not-fixed (不变并不意味着固定)
不变子空间整体保留在自身之中，但其内的向量可以移动。旋转@ex:inv-rotations保持平面$L^\perp$，且不固定该平面中的任何非零向量。而$T$不必将$U$映射到$U$：零算子保持每一个子空间，并将其映射到$\{0\}$。
:::

::: check chk:inv-invariant
经过$(1, 1)$的直线在$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$下是否不变？在$\begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}$下是否不变？
:::
