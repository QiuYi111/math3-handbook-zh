---
title: 超过15
---

阶为16的群有十四个，@fig:cls-counts显示了阶为$n$的群的个数在2的幂处如何骤增。本节介绍阶为$p^3$和16的情形，以及更大阶数的情形下已知的结果，并说明阶型从何处开始不够用。

::: figure fig:cls-counts {fig=a3-cls-counts width=0.95}
阶为$n$的群的个数，其中$n = 1, \dots, 32$。每个条形图的蓝色下半部分表示阿贝尔群，由@prop:fab-count-p-power计数；橙色上半部分表示其余的群。高的条形出现在$n = 16$（14个群）、$n = 24$（15个群）和$n = 32$（51个群）处。
:::

## 阶为 p 的立方

对于$p = 2$，@thm:cls-order-eight找到了五个阶为$p^3$的群：三个阿贝尔群，$D_4$和$Q_8$。对每一个素数，这个数目都相同。

::: proposition prop:cls-p-cubed (阶为 p 的立方的群)
设$p$为素数。阶为$p^3$的群在同构意义下恰好有五个。其中三个是阿贝尔群：$\mathbb{Z}/p^3$、$\mathbb{Z}/p^2 \times \mathbb{Z}/p$和$(\mathbb{Z}/p)^3$。当$p = 2$时，另外两个是$D_4$和$Q_8$。当$p$为奇数时，一个是$3 \times 3$单位上三角矩阵构成的群$U_3(\mathbb{F}_p)$，其中除$e$外的每个元素的阶都是$p$。另一个是半直积$\mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$，其中$\varphi_1(x) = (1 + p) x$，它含有阶为$p^2$的元素。
:::

这里不给出证明。阿贝尔群的部分由@prop:fab-count-p-power和$p(3) = 3$得到。矩阵群是@exr:act-heisenberg和@def:syl-unitriangular构成的群。Hölder 于1893年确定了阶为$p^3$的群，以及阶为$p^4$、$p q^2$和$p q r$的群 [@holder1893]。对于奇数$p$，@exr:cls-p-cubed概述了证明。

## 阶为 16

阶为16的十四个群包括五个阿贝尔群$\mathbb{Z}/16$、$\mathbb{Z}/8 \times \mathbb{Z}/2$、$\mathbb{Z}/4 \times \mathbb{Z}/4$、$\mathbb{Z}/4 \times (\mathbb{Z}/2)^2$和$(\mathbb{Z}/2)^4$，每个对应于4的一种划分。其余的有$D_4 \times \mathbb{Z}/2$、$Q_8 \times \mathbb{Z}/2$，以及第七章中三个非阿贝尔的乘积$\mathbb{Z}/8 \rtimes \mathbb{Z}/2$，其中一个是$D_8$。还有一个群表明，阶型在这一阶失效了。

::: example ex:cls-sixteen (两个有相同阶型的群)
设$G = \mathbb{Z}/4 \rtimes_\varphi \mathbb{Z}/4$，其中$\varphi_1(x) = -x$。记$x = (1, 0)$和$y = (0, 1)$，于是$y x y^{-1} = x^{-1}$，每个元素都可写成$x^i y^j$。

1. 如果$j$是奇数，那么$(x^i y^j)^2 = x^i x^{-i} y^{2j} = y^2$，所以8个元素$x^i y^j$中$j$为奇数的那些阶都是4。
2. 元素$y^2$的作用是恒等，所以8个元素$x^i y^j$中$j$为偶数的那些构成一个同构于$\mathbb{Z}/4 \times \mathbb{Z}/2$的子群。这个子群有三个阶为2的元素和四个阶为4的元素。

所以$G$具有轮廓$1{:}1 \ 2{:}3 \ 4{:}12$。阿贝尔群$\mathbb{Z}/4 \times \mathbb{Z}/4$具有相同的轮廓：一个元素的阶至多为2当且仅当两个分量都属于$\{0, 2\}$。但$\mathbb{Z}/4 \times \mathbb{Z}/4$是阿贝尔群，而$G$不是，因此它们不是同构的。$G$的中心是$\{e, x^2, y^2, x^2 y^2\}$，而$\mathbb{Z}/4 \times \mathbb{Z}/4$的中心包含全部16个元素。
:::

所以@prop:cls-profiles-differ在16阶处失效，这是表格范围之外的第一个阶数。`smallgroups`包中的测试检查了实例：它们发现相同的轮廓但不同的中心。要在更高阶区分群，你需要添加其他不变量，例如中心、子群的数量，或商群的轮廓。@alg:cls-isomorphic的测试解决了每一个具体情形。

## 更大的阶

数量在2的幂处增长得很快。阶为32的群有51个，阶为64的有267个，阶为128的有2328个，阶为256的有56092个，阶为512的有10494213个。阶为1024的群的数量约为$4.9 \cdot 10^{10}$。这些数值是《整数序列在线百科全书》中的序列A000001。

Besche、Eick和O'Brien用计算机构造了阶不超过2000的所有群[@besche2002]。他们的成果构成了计算机代数系统GAP和Magma的小群库，该库列出了阶不超过2000的除1024以外的所有群。在这些系统中，你可以查询阶为24的群，会得到全部15个。

::: check chk:cls-beyond
1. 阶为32的阿贝尔群有多少个？阶为24的呢？
2. 在$\mathbb{Z}/4 \rtimes \mathbb{Z}/4$及@ex:cls-sixteen中，证明$x$与$y$不交换。
3. 证明$1 + p$在$U(p^2)$中的阶为$p$：用二项式定理展开$(1 + p)^k$。
:::
