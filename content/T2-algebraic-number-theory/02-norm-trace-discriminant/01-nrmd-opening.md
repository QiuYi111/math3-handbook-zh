---
title: 什么时候能得到全部整数？
---

第一章证明了：次数为$n$的数域$K$的整数环$\mathcal{O}_K$在$\mathbb{Z}$上有一个含$n$个元素的基（@thm:nfld-integral-basis）。但证明没有说明怎样找到这个基。实际做法是：先取$K$中$n$个容易看到的整数，例如$\mathbb{Q}(\theta)$中的$1, \theta, \theta^2$，再问它们是否已经给出全部整数。本节只用迹这一工具，对两个域手工回答这个问题。

## 2700 种情形的搜索

设$\theta = \sqrt[3]{10}$和$K = \mathbb{Q}(\theta)$。$\theta$的最小多项式是$x^3 - 10$，因此$\operatorname{Tr}(1) = 3$且$\operatorname{Tr}(\theta) = \operatorname{Tr}(\theta^2) = 0$。设$z = r + s\theta + t\theta^2$为$K$中的整数，且$r, s, t$属于$\mathbb{Q}$。乘积$z$、$z\theta$和$z\theta^2$都是$K$中的整数，因此它们的迹在$\mathbb{Z}$中（A7，@lem:intx-trace-integral）。由于$\theta^3 = 10$且$\theta^4 = 10\theta$，这些迹在
$$ \operatorname{Tr}(z) = 3r , \qquad \operatorname{Tr}(z\theta) = 30t , \qquad \operatorname{Tr}(z\theta^2) = 30s . $$ {#eq:nrmd-three-traces}
所以$r$是$\tfrac13$的倍数，且$s$与$t$都是$\tfrac1{30}$的倍数。我们可以用整数改变$r$、$s$和$t$，因为$1$、$\theta$和$\theta^2$是$K$的整数倍。这样还剩下$3 \cdot 30 \cdot 30 = 2700$个数$z$需要检验。

数 2700 是一个行列式的值。由$1, \theta, \theta^2$两两乘积的迹构成的矩阵为
$$ \begin{pmatrix} 3 & 0 & 0 \\ 0 & 0 & 30 \\ 0 & 30 & 0 \end{pmatrix} , \qquad \text{with determinant } -2700 = -3 \cdot 30^2 . $$ {#eq:nrmd-opening-matrix}
2700个数之一是$b = (1 + \theta + \theta^2)/3$。第一章说明$b$是$x^3 - x^2 - 3x - 3$的根。因此$b$是$K$的整数，且不在$\mathbb{Z}[\theta]$中。

## 2 的立方根的域

对于$\theta = \sqrt[3]{2}$，相同的步骤得到条件$3r \in \mathbb{Z}$、$6s \in \mathbb{Z}$和$6t \in \mathbb{Z}$。迹矩阵的行列式为$-108$，因此需要检验108个数。每个数的检验都需要其特征多项式。程序可一次性完成此操作，并仅找到数$0$。所以这里$\mathcal{O}_K = \mathbb{Z}[\theta]$，且$1, \theta, \theta^2$是整数基。

::: example ex:nrmd-two-cubes (两个域，一种方法)
表格显示了两次搜索的共同点以及它们的不同之处。

| $K$ | 候选数 | 其中属于$K$的整数 | $\mathcal{O}_K$ |
| --- | --- | --- | --- |
| $\mathbb{Q}(\sqrt[3]{2})$ | $108 = 2^2 \cdot 3^3$ | $0$ | $\mathbb{Z}[\theta]$ |
| $\mathbb{Q}(\sqrt[3]{10})$ | $2700 = 2^2 \cdot 3^3 \cdot 5^2$ | $0$、$b$和$2b$，除$\mathbb{Z}[\theta]$外 | $\mathbb{Z} + \mathbb{Z}\theta + \mathbb{Z}b$ |

在第二个域中，除$\mathbb{Z}[\theta]$外有三个整数，并且$2700 = 3^2 \cdot 300$。我们将看到，300 是基$1, \theta, b$所给出的计数。
:::

## 搜索不能告诉我们什么

仍有三个问题未解决。首先，搜索过程耗时很长：对于次数为6的数域，可能有上百万种情形。其次，它使用选定基的迹，而我们希望得到一个属于$K$的数。再次，搜索表明不存在其他整数，但并未说明其原因。

$2700 = 3^2 \cdot 300$中的平方$3^2$是通往这三点的方法。在@fig:nrmd-opening中，$1, \theta, \theta^2$的盒子体积是$1, \theta, b$的盒子体积的 3 倍。迹的行列式等于这个体积的平方再乘以一个常因子，因此它按因子$9$变化。遗漏了$\mathcal{O}_K$一部分的整数列表，其盒子体积会多出一个整数因子$m > 1$。于是$m^2$整除它的行列式。对于$-108$和$-2700$，只需检查素数$2$、$3$和$5$；如果行列式不含平方因子，则无须检查。

::: check chk:nrmd-opening
1. 设 $K = \mathbb{Q}(\sqrt 5)$。不超过 $\mathbb{Z}[\sqrt 5]$ 的数 $r + s\sqrt 5$ 中，有多少个通过以 $1, \sqrt 5$ 为基的迹检验？其中哪些是 $K$ 的整数？
2. 说明为何$2b$和$1 + \theta + \theta^2 - b$是同一个数，其中$\theta = \sqrt[3]{10}$。
3. 一个四次域中的四个整数的迹的行列式为$-283$，该值在符号意义上是质数。最后一段暗示了什么？
:::
