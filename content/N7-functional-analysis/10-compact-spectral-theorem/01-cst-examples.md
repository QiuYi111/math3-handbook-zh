---
title: 一根振动的弦
---

一根长度为$1$的弦两端固定。驻波（模）是一种形状$u(x)$保持不变、只有大小在变化的运动，例如$u(x) \cos(\omega t)$。根据波动方程，其形状满足
$$ -u'' = \lambda u , \qquad u(0) = u(1) = 0 , $$
其中$\lambda = \omega^2$（取适当的单位）。除$0$以外的解都是$\sin(n \pi x)$的倍数，其中$\lambda = n^2 \pi^2$，$n = 1, 2, \ldots$。它们就是@fig:cst-opening中的驻波（模）。

## 把弦写成积分方程

第三章的算子$K$是作用在$L^2[0, 1]$上的积分算子，核为$\min(x, y) - x y$。对连续函数$f$，函数$K f$是方程$-u'' = f$满足$u(0) = u(1) = 0$的解（@sec:bop-examples）。因此$K$是微分算子的逆算子，弦的特征值问题就转化为$K$的特征值问题。

::: proposition prop:cst-string (弦与算子$K$)
设$\lambda \in \mathbb{C}$，并设$u$是$[0, 1]$上的连续函数。则$u$二阶连续可导，$-u'' = \lambda u$，$u(0) = u(1) = 0$，当且仅当$u = \lambda K u$。
:::

::: proof
设$u$是该问题的解。函数$f = \lambda u$连续，且$u$和$K f$都满足$-w'' = f$和$w(0) = w(1) = 0$。它们的差$d$满足$d'' = 0$，所以是线性的，并在$0$和$1$处为零。因此$u = K f = \lambda K u$。反之，设$u = \lambda K u$。则$u = K(\lambda u)$，其中$\lambda u$连续，因此$u$二阶连续可导，$-u'' = \lambda u$，且$u(0) = u(1) = 0$。
:::

::: lean prop:cst-string
:::

对于$\lambda \ne 0$，$u = \lambda K u$指出$K u = \mu u$具有$\mu = 1/\lambda$。第9.6节通过这种方式求出了$K$的所有特征值：$\mu_n = 1/(n^2 \pi^2)$，而$\mu_n$的特征空间由$\sin(n \pi x)$张成。@fig:cst-eigenvalues在实轴上展示了它们。这些值为正，逐渐减小，并趋近于$0$，该值位于$\sigma(K)$内，但不是特征值。

::: figure fig:cst-eigenvalues {fig=n7-cst-eigenvalues width=0.8}
$\mu_n = 1/(n^2 \pi^2)$是$K$的$n = 1, \dots, 12$个特征值，以实轴上的点表示，前三个已标注。
:::

## 矩阵与计划

对实对称的$n \times n$矩阵$A$，存在由特征向量组成的标准正交基$v_1, \dots, v_n$，对应实特征值$\alpha_1, \dots, \alpha_n$。这是 A1 中对称矩阵的谱定理（@thm:spectral-real）。在该基下，矩阵是对角的：
$$ A x = \sum_{k=1}^{n} \alpha_k \langle v_k, x \rangle \, v_k . $$
A2 将这一结论推广到正规算子（@thm:spec-complex）。证明中使用了维数：特征多项式有根，或 $\langle x, A x \rangle$在紧单位球面上有最大值。

对于$K$，同样的公式应写成
$$ K f = \sum_{n=1}^{\infty} \frac{1}{n^2 \pi^2} \, \langle e_n, f \rangle \, e_n , \qquad e_n(x) = \sqrt2 \sin(n \pi x) . $$ {#eq:cst-string-expansion}
对于$f = 1$，当$n$为偶数时，系数$\langle e_n, 1 \rangle = \sqrt2 \big( 1 - (-1)^n \big) / (n \pi)$为零，并且$K 1 = \frac12 x (1 - x)$满足$-u'' = 1$。因此该公式断言
$$ \frac{x (1 - x)}{2} = \frac{4}{\pi^3} \Big( \sin \pi x + \frac{\sin 3 \pi x}{27} + \frac{\sin 5 \pi x}{125} + \cdots \Big) . $$
当$x = \frac12$时，这个和就等于正确的值$1 - \frac{1}{27} + \frac{1}{125} - \cdots = \frac{\pi^3}{32}$。第10.2节证明了对每个$f$，以及对每个紧自伴算子，@eq:cst-string-expansion都成立。

无限维带来两个问题。单位球不是紧的，所以$\langle x, T x \rangle$未必能取到上确界，必须用算子的紧性来代替。算子也可能根本没有特征值，例如$V$和$M$（见第8.1节）。第10.2节至第10.4节证明该定理及其推论，第10.5节至第10.8节把它们应用于积分算子和 N4。

::: check chk:cst-examples
1. 求所有$\lambda$，使得$-u'' = \lambda u$有解$u \ne 0$，且$u(0) = 0$，$u'(1) = 0$；并求出这些解。
2. $u(x) = \sin(\pi x) + \sin(2 \pi x)$是$K$的特征向量吗？利用@prop:cst-string。
3. $K 1$展开成的级数在$x = \frac12$处的第一项是$4/\pi^3$。它与$\frac18$相差多少？为什么它会大一些？
:::
