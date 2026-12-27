---
title: 里斯表示定理
---

固定复内积空间$V$中的一个向量$u$。映射$v \mapsto \langle u, v \rangle$是线性的，因为内积在第二个位置是线性的。所以它是$V$上的一个线性泛函，即第3章$V^*$的对偶空间中的元素（@def:dual-space）。本节证明：有限维空间上的每个线性泛函都具有这种形式，且对应的$u$恰好只有一个。这样，泛函就变成了向量。下一节用这一点来定义伴随。

## 定理

::: theorem thm:cip-riesz (里斯表示定理)
设$V$为有限维复内积空间，$\varphi$是$V$上的线性泛函。存在唯一的向量$u$∈$V$，使得
$$ \varphi(v) = \langle u, v \rangle \quad \text{for every } v \text{ in } V . $$
如果$e_1, \dots, e_n$是$V$的正交归一基，则$u = \overline{\varphi(e_1)}\,e_1 + \dots + \overline{\varphi(e_n)}\,e_n$。
:::

::: proof
存在性。令$u = \sum_k \overline{\varphi(e_k)}\,e_k$。由@eq:cip-coordinates写出$v = \sum_k \langle e_k, v \rangle e_k$。由于$\varphi$是线性的，$\varphi(v) = \sum_k \langle e_k, v \rangle\,\varphi(e_k)$。由@eq:cip-first-slot可知，第一个位置是共轭线性的，所以
$$ \langle u, v \rangle = \sum_{k=1}^{n} \overline{\overline{\varphi(e_k)}}\,\langle e_k, v \rangle = \sum_{k=1}^{n} \varphi(e_k)\,\langle e_k, v \rangle = \varphi(v) . $$
唯一性。设对每个$v$都有$\langle u, v \rangle = \langle u', v \rangle$。则对每个$v$都有$\langle u - u', v \rangle = 0$。取$v = u - u'$，得到$\lVert u - u' \rVert^2 = 0$，所以$u = u'$。
:::

::: lean thm:cip-riesz
:::

我们称$u$为$\varphi$的**里斯向量**。公式中$u$的共轭来自第一个位置。例如，泛函$\varphi(z) = z_1 + iz_2$在$\mathbb{C}^2$上的里斯向量是$u = (1, -i)$，因为$\langle u, z \rangle = \overline{1}\,z_1 + \overline{(-i)}\,z_2 = z_1 + iz_2$。

唯一性部分是一个我们经常使用的工具：当两个向量与每一个向量的内积都相同时，这两个向量相等。

## 几何图像

@fig:cip-riesz展示了一个实空间中的例子。在$\mathbb{R}^2$上，泛函$\varphi(x, y) = 2x + y$的里斯向量是$u = (2, 1)$。使$\varphi$取常数的集合是直线，里斯向量垂直于所有这些直线。由柯西-施瓦茨不等式，它的长度是$|\varphi|$在单位向量上的最大值。

::: figure fig:cip-riesz {fig=a2-cip-riesz width=0.8}
泛函$\varphi(x, y) = 2x + y$在$\mathbb{R}^2$上。细线是使$\varphi$取每条线顶端所标数值的集合。里斯向量$u = (2, 1)$（彩色）垂直于这些线。向量$v = (1, 1.5)$满足$\varphi(v) = 3.5$，而$\varphi(v)$等于$v$在$u$所在直线上的投影长度的$\lVert u \rVert$倍。
:::

图给出了一个无需基的$u$的公式。令$\varphi \neq 0$。由秩-零度定理，其核的空间维数为$n - 1$，因此核的正交补是一个一维子空间。令$w \neq 0$为该子空间中的一个向量。则
$$ u = \frac{\overline{\varphi(w)}}{\lVert w \rVert^2}\,w . $$ {#eq:cip-riesz-kernel}
$\varphi(v) = \langle u, v \rangle$两边在$\ker\varphi$处都为0，且在$v = w$处相等。每一个向量都可以表示为$\ker\varphi$的向量与$w$的倍数之和，因此它们处处相等。

::: check chk:cip-riesz-c3
求$\mathbb{C}^3$上泛函$\varphi(z) = 2z_1 - iz_3$的里斯向量。
:::

## 从泛函到向量的映射

记$u_\varphi$为$\varphi$的里斯向量。则$u_{\varphi + \psi} = u_\varphi + u_\psi$，但$u_{c\varphi} = \overline{c}\,u_\varphi$。映射$\varphi \mapsto u_\varphi$是从$V^*$到$V$的共轭线性双射。在$\mathbb{R}$上它是同构，所以A1可以把行向量看成转置后的列向量。

## 例

::: example ex:cip-riesz-poly (在 0 处的取值)
设$V$为复系数多项式$p(x) = a + bx$构成的空间，内积为$\langle p, q \rangle = \int_0^1 \overline{p(x)}\,q(x)\,dx$。泛函$\varphi(p) = p(0)$是线性的。它的里斯向量$u$必须满足$\langle u, 1 \rangle = \varphi(1) = 1$和$\langle u, x \rangle = \varphi(x) = 0$。试着取实向量$u = a + bx$。这两个条件化为$a + \tfrac{b}{2} = 1$和$\tfrac{a}{2} + \tfrac{b}{3} = 0$，解得$a = 4$，$b = -6$。所以
$$ p(0) = \int_0^1 (4 - 6x)\,p(x)\,dx $$
对$V$中每个$p$都成立。当$p = 1 + x$时，积分为$4 - 1 - 2 = 1 = p(0)$。
:::

在N2中，同样的想法给出梯度。函数$f : \mathbb{R}^n \to \mathbb{R}$在一点处的导数是线性泛函$h \mapsto Df(p)h$，而梯度$\nabla f(p)$是它关于点积的里斯向量。所以梯度垂直于$f$的水平集，如@fig:cip-riesz所示。

在无限维空间中，该定理对完备空间上的连续泛函成立，即希尔伯特空间。
