---
title: 非交换群
---

读过A8的读者知道每个有限群的傅里叶变换。

## 大小为一的矩阵 {#sec:fagr-a8-link link=A8}

设$G$是一个有限群，不一定是交换群，写成乘积形式。模长为$1$的$G$的取值只能看出该群的一部分：$\chi(xy) = \chi(yx)$，因此$\chi$无法区分$xy$与$yx$。A8把数$\chi(x)$换成矩阵。它的傅里叶变换（@def:msk-fourier）是
$$ \hat f(\rho) = \sum_{x \in G} f(x) \rho(x) $$
对$G$的每个不可约表示$\rho$成立，而$f$由@thm:chor-fourier-inversion以迹之和的形式还原，因子为矩阵的大小$d_\rho$。那里的证明用到正交关系@thm:chor-orthogonality。对于大小为一的特征，它们就是我们的@thm:fagr-orthogonality。

设$G$是交换群。那么所有不可约表示都有$d_\rho = 1$，并且它们就是特征$\rho \in \hat G$。A8的变换没有共轭，也没有因子$\frac{1}{|G|}$，所以
$$ \hat f(\rho) \text{ in A8} \; = \; |G| \, \hat f(\overline{\rho}) \text{ in Section 9.3.} $$ {#eq:fagr-a8}
A8的逆变换公式变为$f(x) = \frac{1}{|G|} \sum_\rho \rho(x^{-1}) \sum_y f(y) \rho(y)$。取$\chi = \overline{\rho}$，我们有$\rho(x^{-1}) = \chi(x)$，由@eq:fagr-a8，这就是@eq:fagr-inversion。它的第二个公式同样就是普朗歇尔恒等式。这里特征的数量是$|G|$，因为$\sum_\rho d_\rho^2 = |G|$，且每个$d_\rho$都是$1$。
