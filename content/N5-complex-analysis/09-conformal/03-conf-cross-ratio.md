---
title: 交叉比
---

一个莫比乌斯变换有四个复系数，它们只差一个公共因子。所以它有三个自由的复参数，我们期望它由三个点的像来确定。本节证明这一点，证明过程中还给出了一个莫比乌斯变换不改变的数。

## 三个点

让$z_1, z_2, z_3 \in \hat{\mathbb{C}}$互不相同。该映射
$$ S(z) = \frac{(z - z_1)(z_2 - z_3)}{(z - z_3)(z_2 - z_1)} $$ {#eq:conf-to-zero-one-inf}
是一个莫比乌斯变换，满足$S(z_1) = 0$、$S(z_2) = 1$和$S(z_3) = \infty$。它的行列式为$(z_2 - z_3)(z_2 - z_1)(z_1 - z_3) \ne 0$。若其中有一个点是$\infty$，就去掉含它的两个因子：当$z_3 = \infty$时，该变换为$S(z) = \frac{z - z_1}{z_2 - z_1}$；当$z_1 = \infty$时，它为$S(z) = \frac{z_2 - z_3}{z - z_3}$。

::: proposition prop:conf-three-points (三个点确定一个莫比乌斯变换) {lean="none: needs a matrix for each triple of points of the extended plane with several cases for infinity; the proof is long"}
设$z_1, z_2, z_3$是$\hat{\mathbb{C}}$中互不相同的点，$w_1, w_2, w_3$是$\hat{\mathbb{C}}$中互不相同的点。存在唯一的莫比乌斯变换$T$，使得对$j = 1, 2, 3$都有$T(z_j) = w_j$。
:::

::: proof
设$S$是对$z_1, z_2, z_3$的映射@eq:conf-to-zero-one-inf，$R$是对$w_1, w_2, w_3$的同一映射。则$T = R^{-1} \circ S$把$z_j$映到$w_j$。为证唯一性，设$T$是固定$0$、$1$和$\infty$的莫比乌斯变换。由$T(\infty) = \infty$得$c = 0$；由$T(0) = 0$得$b = 0$。于是$T(z) = \frac{a}{d} z$，再由$T(1) = 1$得$a = d$，所以$T$是恒等变换。若$T_1$和$T_2$都把$z_j$映到$w_j$，则$R \circ T_2^{-1} \circ T_1 \circ S^{-1}$固定$0$、$1$和$\infty$，所以$T_1 = T_2$。
:::

这个证明也是一个算法。利用@thm:conf-mobius-group中的矩阵，只需一次求逆和一次$2 \times 2$矩阵的乘积。

::: algorithm alg:conf-three-points (经过三组点的莫比乌斯变换)
1. 给定$z_1, z_2, z_3$中的不同元素和$w_1, w_2, w_3$中的不同元素，在$\hat{\mathbb{C}}$中
2. 把$S$设为@eq:conf-to-zero-one-inf关于$z_1, z_2, z_3$的矩阵，去掉含$\infty$的因子
3. 对$w_1, w_2, w_3$用同样的方法把$R$设为相应矩阵
4. 返回矩阵$R^{-1} S$
:::

在Go中，这三个步骤就是三行代码。程序还用交叉比和圆的像来检验结果。

```go file=examples/N5/mobius/mobius.go region=three
s := ToZeroOneInf(z1, z2, z3)
t := ToZeroOneInf(w1, w2, w3)
return t.Inverse().Compose(s)
```

## 交叉比

::: definition def:conf-cross-ratio (交叉比)
设$z_1, z_2, z_3 \in \hat{\mathbb{C}}$互不相同，$z \in \hat{\mathbb{C}}$。**交叉比**$(z, z_1, z_2, z_3)$为$S(z)$，其中$S$是把$z_1, z_2, z_3$映到$0, 1, \infty$的莫比乌斯变换@eq:conf-to-zero-one-inf。当$z, z_1, z_2, z_3 \in \mathbb{C}$时，
$$ (z, z_1, z_2, z_3) = \frac{z - z_1}{z - z_3} : \frac{z_2 - z_1}{z_2 - z_3} . $$ {#eq:conf-cross-ratio}
:::

::: lean def:conf-cross-ratio
:::

不同的书对这四个点的排列顺序不同。@def:conf-cross-ratio的值是$z$在把$z_1, z_2, z_3$映到$0, 1, \infty$的变换下的像，其他每种顺序都给出六个相关值之一。

::: theorem thm:conf-cross-ratio (交叉比的不变性) {lean="none: this library has only part 1 for points and images that are not infinity"}
设$z_1, z_2, z_3 \in \hat{\mathbb{C}}$互不相同，$z \in \hat{\mathbb{C}}$。

1. 对每一个莫比乌斯变换 $T$, $(T z, T z_1, T z_2, T z_3) = (z, z_1, z_2, z_3)$。
2. 点$z$在$\hat{\mathbb{C}}$中经过$z_1, z_2, z_3$的圆上，当且仅当$(z, z_1, z_2, z_3)$是实数或为$\infty$。
:::

::: proof
1. 设$S$把$z_1, z_2, z_3$映到$0, 1, \infty$。则$S \circ T^{-1}$把$T z_1, T z_2, T z_3$映到$0, 1, \infty$，由@prop:conf-three-points的唯一性可知，它正是定义点$T z_j$的交叉比的变换。它在$T z$处的值为$S(z)$。
2. 三个不同的点恰好在$\hat{\mathbb{C}}$中的一个圆上，$S$把这个圆$C$映成经过$0$、$1$和$\infty$的圆（@thm:conf-circles）。那个圆就是$\mathbb{R} \cup \{\infty\}$。由于$S$是双射，$z \in C$当且仅当$S(z) \in \mathbb{R} \cup \{\infty\}$。
:::

## 对称点

关于实轴的反射将$z$映射为$\bar z$，且保持实轴不变。交叉比将此反射推广到$\hat{\mathbb{C}}$中的每一个圆。

::: definition def:conf-symmetric-points (对称点)
设$C$是$\hat{\mathbb{C}}$中经过互不相同的点$z_1, z_2, z_3$的圆。若$z, z^*$关于$C$**对称**，指的是
$$ (z^*, z_1, z_2, z_3) = \overline{(z, z_1, z_2, z_3)} . $$ {#eq:conf-symmetric}
:::

::: lean def:conf-symmetric-points
:::

对于$C = \mathbb{R} \cup \{\infty\}$，取$z_1, z_2, z_3 = 0, 1, \infty$。此时交叉比就是恒等变换，且$z^* = \bar z$。一般地，$S$把$C$映到$\mathbb{R} \cup \{\infty\}$，$z, z^*$对称当且仅当$S(z^*) = \overline{S(z)}$。这个定义与三个点的选取无关，因为换一组点只是把$S$换成一个固定$\mathbb{R} \cup \{\infty\}$的莫比乌斯变换，而由@prop:conf-three-points，这样的变换有实矩阵。对于圆心为$c$、半径为$R$的圆，对称点是
$$ z^* = c + \frac{R^2}{\overline{z - c}} , \qquad c^* = \infty . $$ {#eq:conf-symmetric-circle}
所以$z^*$在从$c$出发、经过$z$的射线上，距离为$|z^* - c| = R^2/|z - c|$。这就是初等几何中的反演。要证明@eq:conf-symmetric-circle，注意对$C$上的点有$\bar z_j = \bar c + \frac{R^2}{z_j - c} = V(z_j)$，其中$V$是莫比乌斯变换$V(w) = \bar c + \frac{R^2}{w - c}$。由@thm:conf-cross-ratio，
$$ \overline{(z, z_1, z_2, z_3)} = (\bar z, V z_1, V z_2, V z_3) = (V^{-1} \bar z, z_1, z_2, z_3) , $$
所以 $z^* = V^{-1}(\bar z)$，也就是 $\bar c + \frac{R^2}{z^* - c} = \bar z$。这是 @eq:conf-symmetric-circle。

::: theorem thm:conf-symmetry (对称原理)
设$T$是莫比乌斯变换，$z$和$z^*$关于$\hat{\mathbb{C}}$中的圆$C$对称。则$T z$和$T z^*$关于圆$T(C)$对称。
:::

::: proof
圆$T(C)$经过$T z_1, T z_2, T z_3$。由@thm:conf-cross-ratio，得$(T z^*, T z_1, T z_2, T z_3) = (z^*, z_1, z_2, z_3)$，这是$(z, z_1, z_2, z_3) = (T z, T z_1, T z_2, T z_3)$的共轭。
:::

::: lean thm:conf-symmetry
:::

对称点有一种不用交叉比的几何描述。不在$C$上的两点$z \ne z^*$关于$C$对称，当且仅当每个经过$z$和$z^*$的圆都与$C$相交成直角（@exr:conf-symmetry-orthogonal）。@fig:conf-symmetric画出了单位圆的这种情形。

::: figure fig:conf-symmetric {fig=n5-conf-symmetric width=0.48}
单位圆、点$z = 0.5 + 0.25i$及其对称点$z^* = z/|z|^2 = 1.6 + 0.8i$。过$z$和$z^*$的三个圆，以及过这两点的直线，都与单位圆正交。以$m$为圆心、半径为$\rho$的圆与单位圆正交，当且仅当$|m|^2 = 1 + \rho^2$。
:::

对称原理能快速找到莫比乌斯变换。设一个将上半平面映射到单位圆盘的变换把$a$映射到$0$。那么它把$\bar a$，即$a$关于实轴的对称点，映射到$\infty$，即$0$关于单位圆的对称点。因此该变换是$T(z) = k \frac{z - a}{z - \bar a}$，而$|T(0)| = 1$给出$|k| = 1$。

::: check chk:conf-cross-ratio
1. 求将$1, 0, -1$映射到$0, i, \infty$的莫比乌斯变换。
2. 计算 $(i, 1, -1, -i)$，并根据结果判断四个点是否共圆。
3. 求点$3$关于圆$|z - 1| = 1$的对称点。
:::
