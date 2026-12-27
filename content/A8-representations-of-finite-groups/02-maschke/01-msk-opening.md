---
title: 不会撕裂的剪切
---

$V$的子表示$W$具有不变补，当且仅当存在子表示$U$使得$V = W \oplus U$。

## 实数域上的交换

让 $C_2 = \{1, s\}$ 作用于 $\mathbb{R}^2$ 通过 $s(x, y) = (y, x)$。$(1, 1)$ 的直线 $W$ 是一个子表示。为了寻找一个补空间，从任意一个投影到 $W$ 出发，例如 $\pi(x, y) = (x, x)$。其像为 $W$，$\pi$ 在 $W$ 上是恒等映射，但其核是 $y$ 轴，而 $s$ 将其映射到 $x$ 轴。因此 $\pi$ 不是 intertwining 映射：$s\pi \neq \pi s$。现在对 $\pi$ 在群上取平均：
$$ \bar{\pi} = \tfrac{1}{2}\left(\pi + s\pi s^{-1}\right), \qquad s\pi s^{-1}(x, y) = s\pi(y, x) = (y, y), \qquad \bar{\pi}(x, y) = \left(\tfrac{x + y}{2}, \tfrac{x + y}{2}\right) . $$
映射$\bar{\pi}$有三个性质。它的像是$W$。它在$W$上是恒等映射，因为$\pi$和$s\pi s^{-1}$都是恒等映射。并且它与$s$可交换，因为$s\bar{\pi}s^{-1} = \tfrac{1}{2}(s\pi s^{-1} + \pi) = \bar{\pi}$。所以$\bar{\pi}$是到$W$的投影，也是交织映射；它的核，即$(1, -1)$中由$U$张成的直线，由@prop:rgal-kernel-image可知是子表示。因此$\mathbb{R}^2 = W \oplus U$。

## 有两个元素的域上的剪切

设$C_2 = \{1, g\}$通过剪切$g \mapsto A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$作用于$\mathbb{F}_2^2$，并设$W$为$e_1$张成的直线。到$W$的任意投影都有$\pi(x, y) = (x + cy, 0)$的形式，其中$c \in \mathbb{F}_2$。$A^{-1} = A$，
$$ A\pi A^{-1}(x, y) = A\pi(x + y, y) = (x + y + cy, 0), \qquad \pi + A\pi A^{-1} = \begin{pmatrix} 2 & 1 + 2c \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} . $$
和与$A$可交换，但在$W$上它是$2 = 0$倍的单位元，因此会消去$W$而非保持它。在$\mathbb{R}$上，我们将和除以了$2 = |C_2|$。在$\mathbb{F}_2$中无法除以$2$。这并非方法的失败：由@sec:rgal-small可知，$W$不存在不变补空间。一个投影的共轭之和在$W$上是$|G|$倍的单位元，全章的关键在于$|G|$是否在$k$中可逆。

## 完全可约表示

::: definition def:msk-completely-reducible (完全可约表示)
表示$V$（群$G$在$k$上的）称为**完全可约**，当它是不可约子表示的直和$V = V_1 \oplus \dots \oplus V_m$。零表示是空和。
:::

::: lean def:msk-completely-reducible
:::

由@thm:rgal-modules可知，表示是一个$k[G]$-模，且$V$完全可约当且仅当这个模是半单的。所以 A6（@thm:ssm-equivalent）适用：$V$完全可约当且仅当$V$的每个子表示都有不变补。交换表示完全可约，因为$\mathbb{R}^2 = W \oplus U$。$\mathbb{F}_2$上的剪切不是完全可约的，因为它唯一的不可约子表示是$W$，且$W \neq \mathbb{F}_2^2$。由 A6（@prop:ssm-sub-quotient）可知，完全可约表示的子表示和商表示都是完全可约的。

## 剪切作为多项式环上的模

群$C_2$是循环群，所以$C_2$的表示是一个矩阵$A$，满足$A^2 = I$。A4 通过模$V_A$研究一个矩阵，该模在$k[x]$上，作用为$f \cdot v = f(A)v$（A4，@def:canf-module-of-operator）。多项式$x^2 - 1$消去$V_A$，且$k[C_2] \cong k[x]/(x^2 - 1)$。

- 对于$\mathbb{R}$上的交换，$x^2 - 1 = (x - 1)(x + 1)$有两个不同的根，且$V_s \cong \mathbb{R}[x]/(x - 1) \oplus \mathbb{R}[x]/(x + 1)$。这两条直线是$W$和$U$。
- 对于$\mathbb{F}_2$上的剪切，$x^2 - 1 = (x + 1)^2$。向量$e_2$生成$V_A$，因为$(A + I)e_2 = e_1$，所以$V_A \cong \mathbb{F}_2[x]/((x + 1)^2)$。这是 A4 中一个初等因子的形式，见@thm:snf-elementary。该模不可分解，但不是单模。

所以对于循环群，A4（第九章）的结构定理已经能看出这种差别。对于非循环群，表示不再是一个矩阵；当$G$不是阿贝尔群时，$k[G]$甚至不可交换。马施克定理取代了它：它不描述所有模，但说明当特征不整除$|G|$时，所有模都是半单的。

::: check chk:msk-opening
1. 对于交换，把投影$\pi(x, y) = (y, y)$平均到$W$上。你会得到同一个$\bar{\pi}$吗？
2. 在$\mathbb{F}_3$上，剪切$A$的阶为$3$。$\pi + A\pi A^{-1} + A^2\pi A^{-2}$在$W$上是恒等变换，还是$0$？
3. $g \mapsto -1$是否在$C_2$上关于$\mathbb{R}$是完全可约的？
:::
