---
title: 哪些表示是实表示？
---

## 两个群，同一张表

让 $D_4$ 作用于顶点为 $(\pm 1, 0)$ 和 $(0, \pm 1)$ 的正方形，如 @sec:rgal-examples 所示。旋转 $r$ 和反射 $s$ 通过实矩阵实现。
$$ \rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}. $$
它的特征值在$1$、$r^2$、$r$、$s$和$rs$这些类上依次为$\psi = (2, -2, 0, 0, 0)$。四元数群$Q_8$有一个次数为$2$的表示，其矩阵为
$$ \sigma(i) = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \qquad \sigma(j) = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \qquad \sigma(k) = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}. $$
它的特征值在$1$、$-1$、$i$、$j$和$k$这些类上依次为$(2, -2, 0, 0, 0)$。在@prop:ctab-d4-q8的对应下，两个特征相等。@fig:fsi-opening把这两个群并排显示。

能否通过基变换使$\sigma$的矩阵变为实矩阵？假设所有$P\sigma(g)P^{-1}$都是实矩阵。像@thm:msk-invariant-inner-product那样对实内积取平均，就可以把它们放在正交群$O(2)$中。六个矩阵$\pm\sigma(i)$、$\pm\sigma(j)$、$\pm\sigma(k)$互不相同，阶都是$4$，因此$O(2)$中会有六个阶为$4$的元素。$O(2)$中行列式为$-1$的元素是反射，阶为$2$；行列式为$1$的元素是旋转，而只有旋转角为$\pm \pi/2$的旋转阶为$4$。因此$O(2)$中恰有两个阶为$4$的元素，矛盾。所以没有任何基能使$\sigma$变成实矩阵。

表格无法看到这种差异，但通过数方格可以发现。在$D_4$中，具有$x^2 = 1$的元素是$1$、$r^2$以及四个反射。在$Q_8$中，它们是$1$和$-1$。@sec:fsi-square-roots将这些计数与类型联系起来。

## 三种类型

由实矩阵构成的表示具有实值特征标。对于$Q_8$，其逆命题不成立，因此有三种情况。

::: definition def:fsi-type (实型、复型和四元数型)
设$V$是$G$在$\mathbb{C}$上的不可约表示，其特征标为$\chi$。

1. $V$具有**实类型**，如果$V$的某个基使得所有矩阵$\rho(g)$为实矩阵。
2. $V$具有**复类型**如果$\chi$不是实值。
3. $V$ 具有**四元数类型**，当且仅当 $\chi$ 是实值且 $V$ 不具有实类型。
:::

::: lean def:fsi-type
:::

每个不可约表示都恰好有一种类型。我们还说$\chi$具有$V$的类型。平凡特征具有实类型，任何取值为$\pm 1$的特征也具有实类型。特征$\psi$属于$D_4$，具有实类型；特征$\psi$属于$Q_8$，具有四元数类型，如上所述。该名称来源于@thm:fsi-real-realizable：四元数类型的表示是关于四元数的模$\mathbb{H}$。

循环群 $C_3 = \langle g \rangle$的特征是 $1$、$\chi_1$ 和 $\chi_2$，对应于 $\chi_1(g) = \omega$ 和 $\chi_2(g) = \omega^2$，其中 $\omega = e^{2\pi i/3}$。后两个具有复型。它们的和是平面绕 $2\pi/3$ 旋转的特征：
$$ R = \begin{pmatrix} -\frac{1}{2} & -\frac{\sqrt 3}{2} \\ \frac{\sqrt 3}{2} & -\frac{1}{2} \end{pmatrix}, \qquad \operatorname{tr} R = -1 = \omega + \omega^2 . $$
在$\mathbb{R}$上此表示不可约，因为$R$没有实特征向量。在$\mathbb{C}$上它分解为$\omega$和$\omega^2$的特征线，如@fig:fsi-rotation所示。第二章在@sec:msk-fields中遇到过这个例子。

::: figure fig:fsi-rotation {fig=a8-fsi-rotation width=0.9}
左：旋转 $R$ 的阶为 $3$，将 $\mathbb{R}^2$ 的每条直线都移动。右：在 $\mathbb{C}$ 上，$(1, -i)$ 和 $(1, i)$ 的直线保持不变，$R$ 将它们分别乘以 $\omega$ 和 $\omega^2$。
:::

所以，一个在$\mathbb{R}$上不可约的实表示，可以在$\mathbb{C}$上分裂为两个复类型的表示。@sec:fsi-real-algebra表明，这种情况是三种可能情形之一，每种类型对应一种情形。

::: check chk:fsi-opening
1. 求$S_3$的符号特征的类型。
2. 证明：在$D_4$中，所有阶为$4$的元素都是$r$或$r^3$。
3. 设$\chi$为复类型。证明$\overline{\chi}$是不同于$\chi$的不可约特征。
:::
