---
title: 含 p^n 个元素的域
---

$\mathbb{F}_p = \mathbb{Z}/p\mathbb{Z}$是A2和A4的有限域。本节说明每一个有限域的元素个数都是素数的幂，并构建出第一个元素个数不是素数的有限域。

## 有限域的大小

::: definition def:ffld-finite-field (有限域)
**有限域** 是元素个数有限的一个域。有限域也称为 **伽罗瓦域**。
:::

::: lean def:ffld-finite-field
:::

有限域$F$不能包含$\mathbb{Q}$，所以它的特征是一个素数$p$，它的素域是$\mathbb{F}_p$。于是$F$是$\mathbb{F}_p$上的有限维向量空间，维数为$n$，共有$p^n$个元素。这就是A2中的@prop:fld-finite-field-size。用第一章的说法，$F/\mathbb{F}_p$是次数为$n$的有限扩张。

所以没有含6、10或12个元素的域。问题反过来问：对哪些素数幂$q = p^n$，存在含$q$个元素的域，又有多少个？@sec:ffld-exist回答：对每个$q$，在同构意义下恰有一个。

## 由不可约多项式构造一个域

设$f \in \mathbb{F}_p[x]$不可约，次数为$n$。由第一章可知，商环$\mathbb{F}_p[x]/(f)$是一个域，它的元素是次数小于$n$的多项式类。这样的元素共有$p^n$个，每个对应一组$n$个系数的选择。A4证明了每个次数都存在不可约多项式（@cor:irrt-exists），所以对每个$p$和$n$，都存在含$p^n$个元素的域。@sec:ffld-exist给出了另一个不需要计数的证明。

::: example ex:ffld-f4 (四个元素的域)
在$\mathbb{F}_2$上，唯一的不可约二次多项式是$x^2 + x + 1$，因为$x^2$、$x^2 + 1 = (x + 1)^2$和$x^2 + x$都有根。令$\alpha$为$x$在$\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$中的剩余类。域中的元素是$0, 1, \alpha, \alpha + 1$和$\alpha^2 = \alpha + 1$。所以
$$ \alpha \cdot \alpha = \alpha + 1, \quad \alpha(\alpha + 1) = \alpha^2 + \alpha = 1, \quad (\alpha + 1)^2 = \alpha^2 + 1 = \alpha . $$
这个群$\mathbb{F}_4^\times = \{1, \alpha, \alpha^2\}$是阶为3的循环群，且$\alpha^2 = \alpha + 1 = \alpha^{-1}$。
:::

::: pitfall pit:ffld-not-zmod (含四个元素的域不是模4整数环。)
环$\mathbb{Z}/4\mathbb{Z}$也有四个元素，但它不是域：$2 \cdot 2 = 0$。在$\mathbb{F}_4$中有$1 + 1 = 0$，所以它的加法群是$\mathbb{Z}/2 \times \mathbb{Z}/2$，而$\mathbb{Z}/4\mathbb{Z}$有一个加法阶为4的元素。对$n \geq 2$，域$\mathbb{F}_{p^n}$永远不是$\mathbb{Z}/p^n\mathbb{Z}$。
:::

::: example ex:ffld-f8 (八元素域)
三次方程 $x^3 + x + 1$ 在 $\mathbb{F}_2$ 中没有根，因此它是不可约的。在 $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ 中，$x$ 的类 $\alpha$ 满足 $\alpha^3 = \alpha + 1$。它的幂是
$$ \begin{array}{c|ccccccc} k & 0 & 1 & 2 & 3 & 4 & 5 & 6 \\ \hline \alpha^k & 1 & \alpha & \alpha^2 & \alpha + 1 & \alpha^2 + \alpha & \alpha^2 + \alpha + 1 & \alpha^2 + 1 \end{array} $$
以及$\alpha^7 = \alpha^3 + \alpha = 1$。七个幂是七个非零元素。乘积现在是指数的和：$(\alpha + 1)(\alpha^2 + 1) = \alpha^3\alpha^6 = \alpha^9 = \alpha^2$。逆元是差值：$(\alpha + 1)^{-1} = \alpha^{-3} = \alpha^4 = \alpha^2 + \alpha$。@fig:ffld-opening是完整的乘法表。
:::

## 一个包含九个元素的域

在$\mathbb{F}_3$上，平方只有$0$和$1$，所以$-1 = 2$不是平方，$x^2 + 1$不可约。域$\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$就是$\mathbb{F}_3[i]$中满足$i^2 = -1$的域，类似复数。它的元素是$a + bi$，其中$a, b \in \mathbb{F}_3$。

::: example ex:ffld-f9 (九元域中 1 + i 的各次幂)
在$\mathbb{F}_9 = \mathbb{F}_3[i]$中，令$g = 1 + i$。则$g^2 = 1 + 2i + i^2 = 2i$和$g^4 = (2i)^2 = 4i^2 = -4 = 2$。所以$g^8 = 4 = 1$，且$g$的阶为8。它的幂是
$$ 1,\ 1 + i,\ 2i,\ 1 + 2i,\ 2,\ 2 + 2i,\ i,\ 2 + i , $$
正好是八个非零元素（@fig:ffld-f9）。元素$i$的阶是4，所以它给不出所有非零元素。生成元$g$是$x^2 + x + 2$的根，因为$g^2 + g + 2 = 2i + 1 + i + 2 = 0$。所以在另一组坐标下，$\mathbb{F}_3[x]/(x^2 + x + 2)$是同一个域。
:::

::: figure fig:ffld-f9 {fig=a5-ffld-f9 width=0.6}
九个元素 $a + bi$ 到 $\mathbb{F}_9 = \mathbb{F}_3[i]$，列方向为 $a$，行方向为 $b$。箭头遵循幂次 $(1 + i)^k$ 对应的 $k = 0, \dots, 7$；箭头经过每一个非零元素并最终回到 1。
:::

在三个例子中，单个元素在乘法下生成所有非零元素。@sec:ffld-cyclic证明了这种情况总是成立。

::: check chk:ffld-order
1. 是否存在含有15个元素的域？含有25个元素的域？含有27个元素的域？
2. 在$\mathbb{F}_8$的@ex:ffld-f8中，计算$(\alpha^2 + \alpha)(\alpha^2 + \alpha + 1)$和$(\alpha^2 + 1)^{-1}$。
3. 证明 $x^2 + 1$在 $\mathbb{F}_5$上可约，因此 $\mathbb{F}_5[x]/(x^2 + 1)$不是域。
:::
