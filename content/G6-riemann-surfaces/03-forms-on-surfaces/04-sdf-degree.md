---
title: 微分的次数
---

在紧致曲面上，非零的亚纯函数的零点个数等于极点个数。对于亏格为$g$的曲面上的非零亚纯微分，零点与极点的差为$2g - 2$。此处的证明需要曲面上存在一个非常数的亚纯函数。

## 计算零点和极点

设$X$为一个紧致黎曼面，$\omega \neq 0$为其上的亚纯微分。根据第3.3节，它有有限个零点和极点。微分$\omega$的*次数*是其零点数减去极点数，按其阶数计数：
$$ \deg \omega = \sum_{p \in X} \operatorname{ord}_p \omega . $$ {#eq:sdf-degree-def}

::: theorem thm:sdf-degree (微分的次数) {lean="none: the proof needs the genus and the Riemann-Hurwitz formula, which Mathlib does not have"}
设$X$为一个亏格为$g$的紧黎曼面，其上存在一个非常数的亚纯函数。则对于$X$上的每一个非零亚纯微分$\omega$，
$$ \deg \omega = 2g - 2 . $$ {#eq:sdf-degree}
:::

::: proof
*所有度数都相等。* 设$\omega$和$\eta$为非零的亚纯微分。由@prop:sdf-quotient，可以写成$\omega = \varphi \, \eta$，其中$\varphi$是一个非零亚纯函数，并且$\deg \omega = \deg \eta + \sum_p \operatorname{ord}_p \varphi$。最后一项中的和为$0$。对于常数$\varphi$，每一项都是$0$。否则，由@thm:brc-degree可知，$\varphi$取$0$和$\infty$的次数相等。

*$df$的度数。* 设$f$是非常值亚纯函数。它是全纯映射$X \to \mathbb{P}^1$（@prop:rsurf-meromorphic-maps）。设$n$为它的度（@def:brc-degree），$e_p$为它在$p$处的重数（@def:brc-multiplicity）。在$f$的极点$p$处，极点的阶是$e_p$。因此由@eq:sdf-order-df，$\operatorname{ord}_p (df)$在$f(p) \neq \infty$时是$e_p - 1$，在$f(p) = \infty$时是$- e_p - 1 = (e_p - 1) - 2 e_p$。极点处$e_p$之和为$n$，所以$\deg (df) = \sum_p (e_p - 1) - 2n$。对$f \colon X \to \mathbb{P}^1$的黎曼-赫尔维茨公式（@thm:brc-riemann-hurwitz）表明$2g - 2 = n \cdot (-2) + \sum_p (e_p - 1)$。所以$\deg (df) = 2g - 2$。
:::

第四章证明了每一个紧致黎曼面都存在一个非常数的亚纯函数。此后，这一假设可以被去掉。到目前为止的所有例子中都存在这样的函数。

对于定理中的曲面$X$，有三种情况。

- 对于$g = 0$，次数为$-2$，因此每个非零微分都有极点，且$\Omega(X) = 0$。
- 对于$g = 1$，次数为$0$，因此非零的全纯微分没有零点。两个这样的微分之商是全纯函数，所以它是常数，并且$\dim \Omega(X) \leq 1$。
- 对于$g \geq 2$，非零的全纯微分恰好有$2g - 2$个零点（按阶数计算）。

## 例子

| 曲面 | 亏格 | 微分 | 零点 | 极点 | 次数 |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}^1$ | $0$ | $dz$ | 无 | $\infty$，二重 | $-2$ |
| $\mathbb{C}/\Lambda$ | $1$ | $dz$ | 无 | 无 | $0$ |
| $y^2 = x^5 - 1$ | $2$ | $dx/y$ | $\infty$，二重 | 无 | $2$ |
| $y^2 = x^5 - 1$ | $2$ | $x \, dx/y$ | $(0, \pm i)$，一重 | 无 | $2$ |
| 克莱因四次曲线 | $3$ | $dx/f_y$ | $(0 : 1 : 0)$，三重；$(1 : 0 : 0)$，一重 | 无 | $4$ |

::: example ex:sdf-klein-zeros (最后一行)
设$f = x^3 y + y^3 + x$和$P = 1$。在仿射部分，$\omega_1$没有零点，因为那里$x$或$y$可以作为坐标。无穷远点是$(1 : 0 : 0)$和$(0 : 1 : 0)$。由@eq:sdf-plane-infinity及$Q = t^{d - 3} = t$，$\omega_1$在$(1 : 0 : 0)$处的阶数等于$t = Z/X$在该处的阶数。在坐标图$X = 1$中，曲线是$s + s^3 t + t^3 = 0$，因此$t$是$(0, 0)$处的坐标，阶数为$1$。在$(0 : 1 : 0)$处交换$x$和$y$。在坐标图$Y = 1$中，令$r = X/Y$和$t = Z/Y$为坐标，曲线是$r^3 + t + t^3 r = 0$。因此$r$是坐标图，$t = - r^3 + \cdots$，阶数为$3$。总的阶数为$4 = 2 \cdot 3 - 2$。
:::

同样的论证可求得任一光滑平面曲线上$\omega_P$的零点。若$P^* (X, Y, Z) = Z^{d - 3} P(X/Z, Y/Z)$是$P$对应的次数为$d - 3$的齐次形式，则$\omega_P$的零点恰好是$C$上满足$P^* = 0$的点。

::: check chk:sdf-degree
1. 求$d\wp$在$\mathbb{C}/\Lambda$上的零点和极点，并验证@eq:sdf-degree。
2. 紧致曲面$X$上的一个全纯微分恰好有两个零点，阶数分别为$1$和$5$，且$X$上存在一个非常数的亚纯函数。求$X$的亏格。
3. 求$x \, dx/f_y$在克莱因四次曲线上的零点及其阶数。
:::
