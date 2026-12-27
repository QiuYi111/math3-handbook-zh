---
title: 范数与距离
---

点$(4, 6)$到点$(1, 2)$在平面上的距离是多少？它们之间的向量是$(3, 4)$，根据勾股定理，距离为$\sqrt{3^2 + 4^2} = 5$。在空间中，两次应用勾股定理可得长方体边长为$a$、$b$和$c$时对角线的长度$\sqrt{a^2 + b^2 + c^2}$。在$\mathbb{R}^n$中没有图示，我们采用相同的公式作为定义。

::: definition def:euclidean-norm (欧几里得范数)
向量$\mathbf{x}$在$\mathbb{R}^n$中的**欧几里得范数**是这样一个数：
$$ \lVert \mathbf{x} \rVert = \sqrt{\mathbf{x} \cdot \mathbf{x}} = \sqrt{x_1^2 + x_2^2 + \dots + x_n^2} . $$
:::

::: lean def:euclidean-norm
:::

这就是A1中的长度（@def:length）的另一个名称。我们之所以用“范数”这个词，是因为@sec:rn-other-norms中还会出现其他范数，而欧几里得范数是由点积得到的那个。当$n = 1$时，它就是$\sqrt{x^2} = |x|$，即N1中的绝对值。由@prop:length-rules，有$\lVert \mathbf{x} \rVert \ge 0$，等号只在$\mathbf{x} = \mathbf{0}$时成立；并且对每个数$c$，有$\lVert c\mathbf{x} \rVert = |c| \, \lVert \mathbf{x} \rVert$。

## 柯西-施瓦茨不等式

A1用投影（@thm:cauchy-schwarz）证明了不等式$|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$。@fig:rn-cauchy-schwarz回顾了这个图形。写成坐标形式，它是关于数之和的不等式，并且有一个只用到实数的那个不等式$2ab \le a^2 + b^2$的证明。这个不等式成立，是因为$a^2 + b^2 - 2ab = (a - b)^2 \ge 0$。

::: figure fig:rn-cauchy-schwarz {fig=n2-cauchy-schwarz width=0.7}
$\mathbf{y}$在$\mathbf{x}$所在直线上的投影是向量$\mathbf{p}$，长度为$|\mathbf{x} \cdot \mathbf{y}| / \lVert \mathbf{x} \rVert$。向量$\mathbf{p}$和$\mathbf{y} - \mathbf{p}$互相垂直，所以$\mathbf{p}$的长度不超过$\mathbf{y}$。这就是柯西-施瓦茨不等式，当$\mathbf{y}$在这条直线上时取等号。
:::

::: proposition prop:rn-cauchy-schwarz-sums (求和的柯西-施瓦茨不等式)
设$x_1, \dots, x_n$和$y_1, \dots, y_n$为实数。则
$$ \Big| \sum_{i=1}^{n} x_i y_i \Big| \le \sum_{i=1}^{n} |x_i y_i| \le \Big( \sum_{i=1}^{n} x_i^2 \Big)^{1/2} \Big( \sum_{i=1}^{n} y_i^2 \Big)^{1/2} . $$ {#eq:rn-cauchy-schwarz}
写成向量形式，对所有$\mathbb{R}^n$中的$\mathbf{x}$和$\mathbf{y}$，有$|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$。
:::

::: proof
第一个不等式是N1中的三角不等式（@thm:reals-triangle），应用了$n - 1$次。对于第二个不等式，如果$\mathbf{x} = \mathbf{0}$或$\mathbf{y} = \mathbf{0}$，两边都是0。否则令$\mathbf{u} = \mathbf{x} / \lVert \mathbf{x} \rVert$和$\mathbf{v} = \mathbf{y} / \lVert \mathbf{y} \rVert$，使$\sum u_i^2 = \sum v_i^2 = 1$。对$a = |u_i|$和$b = |v_i|$，由$2ab \le a^2 + b^2$得
$$ \sum_{i=1}^{n} |u_i v_i| \le \sum_{i=1}^{n} \frac{u_i^2 + v_i^2}{2} = \frac{1 + 1}{2} = 1 . $$
由于$|x_i y_i| = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert \, |u_i v_i|$，乘以$\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$得到第二个不等式。
:::

::: lean prop:rn-cauchy-schwarz-sums
:::

这个证明也说明了等号何时成立。步骤$2|u_i||v_i| \le u_i^2 + v_i^2$只有在$|u_i| = |v_i|$时才是等号，而第一个不等式只有在所有乘积$x_i y_i$同号时才是等号。两式合起来，对非零向量，$|\mathbf{x} \cdot \mathbf{y}| = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$成立当且仅当$\mathbf{u} = \mathbf{v}$或$\mathbf{u} = -\mathbf{v}$，也就是$\mathbf{y}$是$\mathbf{x}$的倍数时。这与A1一致。

由这个不等式，对非零向量，商$\mathbf{x} \cdot \mathbf{y} / (\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert)$介于$-1$和$1$之间，因此在每个$\mathbb{R}^n$中，A1中的角（@def:angle）都存在。如同A1中一样，可得三角不等式（@thm:triangle-inequality）：
$$ \lVert \mathbf{x} + \mathbf{y} \rVert^2 = \lVert \mathbf{x} \rVert^2 + 2\, \mathbf{x} \cdot \mathbf{y} + \lVert \mathbf{y} \rVert^2 \le \lVert \mathbf{x} \rVert^2 + 2 \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert + \lVert \mathbf{y} \rVert^2 = \big( \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert \big)^2 , $$
所以 $\lVert \mathbf{x} + \mathbf{y} \rVert \le \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$。

::: example ex:rn-cauchy-schwarz-uses (柯西-施瓦茨不等式的两种用途)
1. 对正数$a_1, \dots, a_n$，取$x_i = \sqrt{a_i}$和$y_i = 1/\sqrt{a_i}$。于是$\sum x_i y_i = n$，由@eq:rn-cauchy-schwarz得$n^2 \le (a_1 + \dots + a_n)(1/a_1 + \dots + 1/a_n)$。当$n = 2$、$a_1 = 1$和$a_2 = 4$时，这就是$4 \le 5 \cdot \tfrac54$。
2. 对每个$i$取$y_i = 1$，得$|x_1 + \dots + x_n| \le \sqrt n \, \lVert \mathbf{x} \rVert$。所以$n$个数的平均数不超过它们平方的平均数的平方根。
:::

## 距离

::: definition def:distance-rn ($\mathbb{R}^n$中的距离)
两点$\mathbf{x}$和$\mathbf{y}$在$\mathbb{R}^n$之间的**距离**是这个数
$$ d(\mathbf{x}, \mathbf{y}) = \lVert \mathbf{x} - \mathbf{y} \rVert = \sqrt{(x_1 - y_1)^2 + \dots + (x_n - y_n)^2} . $$
:::

::: lean def:distance-rn
:::

对于$n = 1$而言，这是$|x - y|$，即N1的距离。对于$\mathbb{R}^4$中的$(1, 2, 3, 4)$和$(2, 0, 3, 6)$两点，其距离为$\sqrt{1 + 4 + 0 + 4} = 3$。

::: proposition prop:rn-distance-rules (距离的规则)
对于$\mathbb{R}^n$上的任意三点$\mathbf{x}$、$\mathbf{y}$和$\mathbf{z}$：

1. $d(\mathbf{x}, \mathbf{y}) \ge 0$，且仅当$\mathbf{x} = \mathbf{y}$时$d(\mathbf{x}, \mathbf{y}) = 0$；
2. $d(\mathbf{x}, \mathbf{y}) = d(\mathbf{y}, \mathbf{x})$;
3. $d(\mathbf{x}, \mathbf{z}) \le d(\mathbf{x}, \mathbf{y}) + d(\mathbf{y}, \mathbf{z})$.
:::

::: proof
第1和第2部分由范数的性质得出，见$\lVert -\mathbf{v} \rVert = \lVert \mathbf{v} \rVert$。第3部分将三角不等式应用于$\mathbf{x} - \mathbf{z} = (\mathbf{x} - \mathbf{y}) + (\mathbf{y} - \mathbf{z})$。
:::

::: lean prop:rn-distance-rules
:::

第三部分也称为三角不等式：经过$\mathbf{y}$的路径永远不比直接路径短。具有@prop:rn-distance-rules三个性质的点对函数是一个[度量]{.idx}。后续各卷研究带有度量的空间，而第二章的许多内容在这些空间中同样成立。

距离决定坐标。由于$\lVert \mathbf{x} \rVert^2$是包含$x_i^2$的平方和，
$$ |x_i - y_i| \le d(\mathbf{x}, \mathbf{y}) \quad \text{for each } i . $$ {#eq:rn-coordinate-bound}
所以如果两个点接近，那么每一对坐标也接近。反过来也成立：如果$|x_i - y_i| \le \delta$对于每个$i$，则$d(\mathbf{x}, \mathbf{y}) \le \sqrt{n\delta^2} = \sqrt n \, \delta$。@sec:rn-other-norms将这两个事实转化为范数之间的不等式。

::: pitfall
范数不是坐标绝对值的和。对于$\mathbf{x} = (3, 4)$，$\lVert \mathbf{x} \rVert = 5$，而$|3| + |4| = 7$。同样，$\lVert \mathbf{x} + \mathbf{y} \rVert$一般小于$\lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$：对于$\mathbf{x} = (1, 0)$和$\mathbf{y} = (0, 1)$，两边分别是$\sqrt 2$和$2$。
:::

::: check chk:rn-norm
1. 计算 $\lVert (1, -2, 2, 4) \rVert$，以及 $(1, 1, 1)$ 与 $(3, -1, 0)$ 之间的距离。
2. 检验 Cauchy-Schwarz 不等式对 $\mathbf{x} = (1, 2, 3)$ 和 $\mathbf{y} = (4, 5, 6)$ 成立的情况，并找出满足该等式的向量 $\mathbf{y}$，对应的 $\mathbf{x}$。
3. 求所有点 $\mathbf{x}$ 在 $\mathbb{R}^2$ 上满足 $d(\mathbf{x}, (0, 0)) = d(\mathbf{x}, (2, 0))$。
:::
