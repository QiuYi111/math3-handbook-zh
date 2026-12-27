---
title: 独立随机变量
---

掷一个红骰子和一个蓝骰子。红骰子的点数不会影响蓝骰子的点数：36个点数组合的概率都是$\frac{1}{36} = \frac16 \cdot \frac16$。在联合概率质量函数表中，每个格子的值都是它所在行与列的两个边缘概率之积。比较@sec:jd-joint-densities中的硬币实验：那里格子$(0, 3)$为空，但两个边缘概率都为正。前两次抛掷中正面的次数确实能告诉我们关于总次数的一些信息。

## 定义

::: definition def:independent-random-variables (独立随机变量)
一个概率空间上的随机变量$X_1, \ldots, X_n$称为**独立的随机变量**，如果
$$ \mathbb{P}(X_1 \in B_1, \ldots, X_n \in B_n) = \mathbb{P}(X_1 \in B_1) \cdots \mathbb{P}(X_n \in B_n) $$
对所有博雷尔集$B_1, \ldots, B_n \subseteq \mathbb{R}$。如果任意有限个随机变量都相互独立，那么这个无限族随机变量就相互独立。
:::

::: lean def:independent-random-variables
:::

对集合$I$之外的指标取$B_i = \mathbb{R}$：这样乘积公式就对指标在$I$中的那些变量成立。因此，对每个博雷尔集的选取，事件$\{X_1 \in B_1\}, \ldots, \{X_n \in B_n\}$都在@def:mutually-independent的意义下相互独立。

第三章使用了一个看似较弱的条件，即只用半直线$B_i = (-\infty, x_i]$。下一个定理表明它与此条件是等价的。

::: theorem thm:jd-independence-criterion (由分布函数判断独立性)
随机变量$X_1, \ldots, X_n$独立当且仅当它们的联合分布函数是边缘分布函数的乘积：
$$ \mathbb{P}(X_1 \le x_1, \ldots, X_n \le x_n) = F_{X_1}(x_1) \cdots F_{X_n}(x_n) \qquad \text{for all } x_1, \ldots, x_n \in \mathbb{R} . $$
:::

::: proof
如果变量相互独立，则取$B_i = (-\infty, x_i]$。对于逆命题，我们给出$n = 2$的证明；一般情况只是多了一些下标。假设$F_{X,Y}(x, y) = F_X(x) F_Y(y)$。@thm:jd-joint-cdf-properties的矩形公式给出
$$ \mathbb{P}(a < X \le b, c < Y \le d) = \big(F_X(b) - F_X(a)\big)\big(F_Y(d) - F_Y(c)\big) = \mathbb{P}(a < X \le b) \, \mathbb{P}(c < Y \le d) . $$
因此，联合分布$\mu_{X,Y}$与两个边缘分布的乘积在所有矩形上都一致。二者都是$\mathcal{B}(\mathbb{R}^2)$上的概率测度，而@thm:jd-joint-cdf-determines依据的N6唯一性定理表明，它们在平面上的所有博雷尔集上都一致，特别是它们在$B_1 \times B_2$上也一致。
:::

::: lean thm:jd-independence-criterion
:::

@ex:jd-min-max-cdf的坐标$U$和$V$相互独立，且都服从均匀分布，因为$F_{U,V}(s, t) = st$。对于直线上的任意概率分布，都存在相互独立且服从这些分布的随机变量，甚至存在无限序列：@thm:cp-coin-tossing说明了这一思路，N6给出了证明。

## 可以分解为乘积的概率质量函数与密度

::: theorem thm:independence-product-density (独立性与边缘分布的乘积)
1. 离散随机变量$X$和$Y$独立当且仅当$p_{X,Y}(x, y) = p_X(x) \, p_Y(y)$对所有$x$和$y$成立。
2. 设$X$和$Y$的密度分别为$f_X$和$f_Y$。若$X$和$Y$相互独立，则$f(x, y) = f_X(x) f_Y(y)$是$(X, Y)$的联合密度。反之，若$(X, Y)$有形式为$f(x, y) = g(x) h(y)$的联合密度，且$g, h \ge 0$，则$X$和$Y$相互独立，并且对某个常数$c > 0$，有$f_X = c g$和$f_Y = h / c$。
:::

::: proof
1. 若$X$和$Y$独立，则取$B_1 = \{x\}$和$B_2 = \{y\}$。反之，假设概率质量函数可以分解，并设$X$的取值在$S_1$中，$Y$的取值在$S_2$中。对于博雷尔集$B_1$和$B_2$，事件$\{X \in B_1, Y \in B_2\}$是事件$\{X = x, Y = y\}$的互不相交的并，其中$x \in B_1 \cap S_1$和$y \in B_2 \cap S_2$。非负项的双重和可以按任意顺序计算，因此
$$ \mathbb{P}(X \in B_1, Y \in B_2) = \sum_{x \in B_1 \cap S_1} \sum_{y \in B_2 \cap S_2} p_X(x) \, p_Y(y) = \mathbb{P}(X \in B_1) \, \mathbb{P}(Y \in B_2) . $$

2. 假设两变量相互独立。在矩形上，乘积的累次积分可以拆成两个积分的乘积：
$$ \begin{aligned} \int_a^b \!\! \int_c^d f_X(x) f_Y(y) \, dy \, dx &= \int_a^b f_X \cdot \int_c^d f_Y = \mathbb{P}(a < X \le b) \, \mathbb{P}(c < Y \le d) \\ &= \mathbb{P}(a < X \le b, c < Y \le d) . \end{aligned} $$
所以$f_X(x) f_Y(y)$满足@def:joint-density。反之，设$f = g(x) h(y)$为联合密度，并令$c = \int h$。总体积为$\int g \cdot \int h = 1$，因此$\int g = 1/c$。由@prop:jd-marginal-density得$f_X(x) = g(x) \int h = c\,g(x)$和$f_Y(y) = h(y) / c$。于是
$$ F_{X,Y}(x, y) = \int_{-\infty}^x g \cdot \int_{-\infty}^y h = \int_{-\infty}^x f_X \cdot \int_{-\infty}^y f_Y = F_X(x) F_Y(y) , $$
再由@thm:jd-independence-criterion就得到独立性。
:::

::: lean thm:independence-product-density
:::

::: example ex:jd-independence-tests (三种密度)
1. 在$[0, 1]^2$上取$f(x, y) = 4xy$，即$(2x)(2y)$，因此$X$和$Y$相互独立，二者在$[0, 1]$上的密度都是$2t$。
2. $f(x, y) = x + y$取在$[0, 1]^2$上（@ex:jd-x-plus-y）：两个边缘分布的乘积是$(x + \frac12)(y + \frac12)$，它在$(0, 0)$处与$x + y$不同，且在该点附近也不同。因此$X$和$Y$不独立。
3. $f(x, y) = 2$取在三角形$0 \le x \le y \le 1$上（@ex:jd-min-max-density）：两个边缘密度是$2(1 - x)$和$2y$，它们的乘积在$(0.9, 0.1)$处为正，而那里$f = 0$。因此，较小值与较大值不独立。
:::

第三种情况是一个容易误判的地方。公式“2”看起来像是常数的乘积，但密度其实是$2 \cdot \mathbf{1}\{x \le y\}$，而三角形的示性函数无法分解成乘积。@fig:jd-independent-dependent展示了这一区别。

::: figure fig:jd-independent-dependent {fig=p1-independent-dependent width=1}
(a) 单位正方形上的300个独立均匀点$(U, V)$：它们均匀地填满正方形，任意一条竖直条带看起来都和别的条带一样。(b) 同样的点，把坐标排好序后记为$(\min, \max)$：所有点都在对角线上方。知道$X = \min(U, V)$接近0.8，就推出$Y = \max(U, V)$必定大于0.8。
:::

## 独立变量的函数

::: proposition prop:jd-functions-independent (独立变量的函数)
设$X_1, \ldots, X_n$相互独立，设$g_1, \ldots, g_n : \mathbb{R} \to \mathbb{R}$为函数，使得每当$B$是Borel集时，每个$g_i^{-1}(B)$也是Borel集，如同在连续或单调$g_i$的情形。则$g_1(X_1), \ldots, g_n(X_n)$相互独立。若变量是离散的，则对于$1 \le k < n$，任何$(X_1, \ldots, X_k)$的函数与任何$(X_{k+1}, \ldots, X_n)$的函数相互独立。
:::

::: proof
对于博雷尔集$B_i$，有$\{g_i(X_i) \in B_i\} = \{X_i \in g_i^{-1}(B_i)\}$，并且集合$g_i^{-1}(B_i)$也是博雷尔集。因此，关于$g_i(X_i)$的乘积公式，就是关于$X_i$的、把集合换成其他集合后的乘积公式。对于第二个结论，令$V = (X_1, \ldots, X_k)$和$W = (X_{k+1}, \ldots, X_n)$。取单点集时的乘积公式给出：对所有取值$v$和$w$，都有$\mathbb{P}(V = v, W = w) = \mathbb{P}(V = v) \, \mathbb{P}(W = w)$。所以$V$和$W$是相互独立的离散随机向量。第1部分的@thm:independence-product-density的证明，把点$x$和$y$换成$v$和$w$，于是对任意函数$G$和$H$都得到$\mathbb{P}(G(V) \in B, H(W) \in C) = \mathbb{P}(G(V) \in B) \, \mathbb{P}(H(W) \in C)$。
:::

::: lean prop:jd-functions-independent
:::

分组结论无需“离散”一词也成立，这是由N6的唯一性定理所保证的。我们仅在离散变量以及具有联合密度的变量上使用该结论，此时它源于因式分解的密度性质。

::: example ex:jd-geometric-gaps (例题：成功之间的等待时间)
在第五章中，成功概率为$p$的独立试验里，第$r$次成功所在的试验序号$N_r$曾写成$N_r = G_1 + \cdots + G_r$（@prop:dl-negative-binomial-sum）。这里$G_i$表示从第$i - 1$次成功之后到第$i$次成功之间的试验次数。下面证明$G_1, \ldots, G_r$相互独立。对于正整数$g_1, \ldots, g_r \ge 1$，事件$\{G_1 = g_1, \ldots, G_r = g_r\}$确定了前$g_1 + \cdots + g_r$次试验的结果：在每个长度为$g_i$的区块中，先有$g_i - 1$次失败，然后有1次成功。因此
$$ \mathbb{P}(G_1 = g_1, \ldots, G_r = g_r) = \prod_{i=1}^r (1 - p)^{g_i - 1} p . $$
对所有$g_j$求和，其中$j \ne i$：每个因子$(1 - p)^{g_j - 1} p$的和为1，因此$\mathbb{P}(G_i = g_i) = (1 - p)^{g_i - 1} p$，即几何分布律。联合概率质量函数是这些边缘分布的乘积，所以等待时间相互独立，由@thm:independence-product-density中第1部分对$r$个变量得出。
:::

::: pitfall pit:jd-region-not-product (一种看起来像乘积的密度)
联合密度仅在它是整个平面上的乘积形式（包含其区域的指示函数）时才可分解。如果$f > 0$所表示的区域不是矩形（或两个集合的乘积），则无论该区域上的公式如何，变量都是相关的。存在一个区域外的点，使得两个边缘分布均为正。
:::

::: check chk:jd-independence
1. 在@fig:jd-joint-pmf-table的硬币表格中，找出一个单元格显示$X$和$Y$相互依赖。
2. $X$ 和 $Y$ 在 $f(x, y) = 6 e^{-2x - 3y}$ 对 $x, y > 0$ 的情况下是否独立？求边际密度。
3. 设$X$、$Y$相互独立且在$[0, 1]$上均匀分布。$X + Y$与$X - Y$相互独立吗？观察$X + Y$接近2的点。
:::
