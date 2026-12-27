---
title: 一个盒子上的积分
---

在 N1 中，我们对一个闭区间进行积分$[a, b]$。在$\mathbb{R}^n$中，扮演相同角色的最简单的集合是盒子：闭区间的乘积。在$\mathbb{R}^2$中的盒子是边与坐标轴平行的矩形，而在$\mathbb{R}^3$中的盒子是像砖块一样的长方体。

::: definition def:box (盒子)
$\mathbb{R}^n$ 中的**盒子**是一个集合
$$ Q = [a_1, b_1] \times [a_2, b_2] \times \dots \times [a_n, b_n] = \{ \mathbf{x} \in \mathbb{R}^n : a_i \le x_i \le b_i \text{ for } i = 1, \dots, n \} , $$
以$a_i < b_i$表示每个$i$。其体积是各边长的乘积。
$$ v(Q) = (b_1 - a_1)(b_2 - a_2) \cdots (b_n - a_n) . $$
:::

::: lean def:box
:::

在$\mathbb{R}^2$中，体积是面积；在$\mathbb{R}^1$中，盒子是一个闭区间，其体积是它的长度。盒子是闭且有界的，因此由@thm:heine-borel可知它是紧致的。

## 盒子的划分

要将一个盒子切成更小的盒子，需将每条边分成若干段，如@def:ri-partition所示。

::: definition def:box-partition (盒子的分割) {lean="none: this library uses the Lebesgue integral of Mathlib and has no partitions of a box"}
设$Q = [a_1, b_1] \times \dots \times [a_n, b_n]$为一个长方体。一个**长方体的划分**$Q$是一组列表$P = (P_1, \dots, P_n)$，其中每个$P_i$是区间$[a_i, b_i]$的一个划分。若$P_i$将$[a_i, b_i]$划分为区间$I_{i,1}, \dots, I_{i,k_i}$，则$P$的子长方体是这些长方体。
$$ R = I_{1,j_1} \times I_{2,j_2} \times \dots \times I_{n,j_n} , $$
每个指标组$j_1, \dots, j_n$对应一个子盒子。如果每个$P'_i$都包含$P_i$的所有点，那么$Q$的划分$P'$就是$P$的细化。
:::

一个划分有$k_1 k_2 \cdots k_n$个子盒子。@fig:mult-box-partition展示了一个矩形的划分，一边分成 4 个区间，另一边分成 3 个区间，共 12 个子盒子。两个子盒子最多只共用一个面，它们合起来填满$Q$。

::: figure fig:mult-box-partition {fig=n2-box-partition width=0.55}
盒子$Q = [0, 3] \times [0, 2]$的一个划分。边$[0, 3]$在$0.8$、$1.5$和$2.3$处切开，边$[0, 2]$在$0.7$和$1.2$处切开。共有$4 \cdot 3 = 12$个子盒子，其中子盒子$[0.8, 1.5] \times [1.2, 2]$涂了色。
:::

::: lemma lem:mult-volume-sum (体积相加) {lean="none: the statement uses partitions of a box, which this library has not defined yet"}
设$P$为盒$Q$的一个划分。则$P$的子盒的体积之和为$v(Q)$。
:::

::: proof
设$P_i$把$[a_i, b_i]$分成$k_i$个区间，记第$j$个区间的长度为$h_{i,j}$。这些长度之和等于$b_i - a_i$。展开这$n$个和的乘积：
$$ v(Q) = \prod_{i=1}^n (b_i - a_i) = \prod_{i=1}^n \sum_{j=1}^{k_i} h_{i,j} = \sum_{j_1, \dots, j_n} h_{1,j_1} \cdots h_{n,j_n} . $$
每个末尾求和中的项是一个子长方体的体积，且每个子长方体仅出现一次。
:::

$Q$的两个划分$P$和$P'$有公共细化：在每一边取$P_i$和$P'_i$中所有的点。

## 下和与上和

设$f \colon Q \to \mathbb{R}$有界。对于划分$P$的每一个子方块$R$，令
$$ m_R(f) = \inf \{ f(\mathbf{x}) : \mathbf{x} \in R \} , \qquad M_R(f) = \sup \{ f(\mathbf{x}) : \mathbf{x} \in R \} . $$
$f$的下和与上和为$P$
$$ L(f, P) = \sum_R m_R(f) \, v(R) , \qquad U(f, P) = \sum_R M_R(f) \, v(R) , $$ {#eq:mult-sums}
对$P$中的每一个小盒$R$都有一项。当$f \ge 0$和$n = 2$时，项$m_R(f) \, v(R)$是底面为$R$、位于函数$f$图像下方的柱体的体积，如本章开头的@fig:mult-riemann-boxes所示。因此，下和是位于图像下方的柱体组成的固体的体积，上和是包含图像下方区域的柱体组成的固体的体积。

::: lemma lem:mult-refinement (细化) {lean="none: the statement uses lower and upper sums over partitions of a box, which this library has not defined yet"}
设$f \colon Q \to \mathbb{R}$有界。

1. 如果$P'$是$P$的细化，则$L(f, P) \le L(f, P')$和$U(f, P') \le U(f, P)$。
2. 对于$Q$的任意两个划分$P$和$P'$，都有$L(f, P) \le U(f, P')$。
:::

::: proof
1. $P$的每个子盒子$R$被$P'$切成子盒子$R'$，这些子盒子构成$R$的一个划分。由@lem:mult-volume-sum知，它们的体积之和为$v(R)$。在每个$R'$上，$f$的下确界不小于它在较大集合$R$上的下确界，所以
$$ m_R(f) \, v(R) = \sum_{R' \subseteq R} m_R(f) \, v(R') \le \sum_{R' \subseteq R} m_{R'}(f) \, v(R') . $$
把所有$R$加起来，得到$L(f, P) \le L(f, P')$。上和的证明相同，只是不等号方向相反。
2. 设$P''$是$P$和$P'$的公共细化。由第一部分，$L(f, P'') \le U(f, P'')$，因为在每个子盒子上都有$m_R(f) \le M_R(f)$。所以
$$ L(f, P) \le L(f, P'') \le U(f, P'') \le U(f, P') . $$
:::

## 积分

因此，每个下和都不超过每个上和。积分的定义现在与N1中一致。

::: definition def:riemann-integral-box (盒子上的积分) {lean="none: this library uses the Lebesgue integral of Mathlib and has no lower and upper integrals"}
设$Q$是$\mathbb{R}^n$中的盒子，$f \colon Q \to \mathbb{R}$有界。$f$的下积分是$L(f, P)$在$Q$的所有划分$P$上的上确界，上积分是$U(f, P)$的下确界。如果二者相等，就称$f$在$Q$上可积，它们的共同值称为$f$在$Q$上的积分，
$$ \int_Q f = \int_Q f(\mathbf{x}) \, d\mathbf{x} . $$
对于$n = 2$我们也写作$\iint_Q f(x, y) \, dA$，称之为**二重积分**。对于$n = 3$我们写作$\iiint_Q f(x, y, z) \, dV$，称之为**三重积分**。所有这些都属于**多重积分**。
:::

由@lem:mult-refinement可知，下积分不超过上积分。N1 的判别法（@thm:riemann-criterion）证明相同，可以沿用。

::: proposition prop:mult-riemann-criterion (盒子上的黎曼判别法) {lean="none: the statement uses lower and upper sums over partitions of a box, which this library has not defined yet"}
有界函数$f \colon Q \to \mathbb{R}$可积，当且仅当对每个$\varepsilon > 0$，都存在$Q$的一个划分$P$，使得$U(f, P) - L(f, P) < \varepsilon$。这时对每个划分$P$，都有$L(f, P) \le \int_Q f \le U(f, P)$。
:::

::: proof
若$f$可积，积分为$I$，就取$P'$使$L(f, P') > I - \varepsilon/2$，再取$P''$使$U(f, P'') < I + \varepsilon/2$。由@lem:mult-refinement，它们的公共细化$P$满足$U(f, P) - L(f, P) < \varepsilon$。反过来，对每个划分$P$，下积分和上积分都在$L(f, P)$和$U(f, P)$之间，所以两者之差小于每个$\varepsilon > 0$，因此二者相等。
:::

::: example ex:mult-xy (单位正方形上的函数$xy$)
设$f(x, y) = xy$在$Q = [0, 1] \times [0, 1]$上，并设$P$把两条边都分成$n$等份。子盒子$R_{ij} = [\frac{i-1}{n}, \frac{i}{n}] \times [\frac{j-1}{n}, \frac{j}{n}]$的体积为$1/n^2$。因为$f$关于$x$和$y$都是递增的，它在$R_{ij}$上的最小值为$(i - 1)(j - 1)/n^2$，最大值为$ij/n^2$。二重和可以拆成两个乘积：
$$ L(f, P) = \frac{1}{n^4} \sum_{i=1}^n \sum_{j=1}^n (i - 1)(j - 1) = \frac{1}{n^4} \Big( \sum_{i=1}^n (i - 1) \Big)^2 = \Big( \frac{n - 1}{2n} \Big)^2 . $$
同理 $U(f, P) = \big(\frac{n + 1}{2n}\big)^2$。差值为$U - L = \frac{(n+1)^2 - (n-1)^2}{4n^2} = \frac1n$，所以由@prop:mult-riemann-criterion知$f$可积。两个和都趋于$\frac14$，所以$\iint_Q xy \, dA = \frac14$。
:::

和 N1（@def:riemann-sum）中一样，黎曼和是在每个子盒子中取一点$\mathbf{t}_R$，再求和$\sum_R f(\mathbf{t}_R) \, v(R)$。它介于$L(f, P)$和$U(f, P)$之间。所以对可积函数，当$U(f, P) - L(f, P)$很小时，黎曼和与积分很接近。

::: check chk:mult-boxes
1. 在$f(x, y) = x + y$上取$Q = [0, 1] \times [0, 2]$，并将每条边分成两个相等的区间。计算$L(f, P)$和$U(f, P)$。
2. 证明常数函数$c$在每个盒子$Q$上可积，且$\int_Q c = c \, v(Q)$。
:::
