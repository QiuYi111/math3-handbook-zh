---
title: 域上的绝对值
---

## 定义

通常的绝对值与 $p$-进绝对值满足相同的三条规则。我们将它们作为定义，并询问还有哪些其他东西满足这些规则。

::: definition def:padl-absolute-value (绝对值)
设 $F$ 为一个域。**域上的绝对值** $F$ 是一个函数，给每个 $x \in F$ 指定一个实数 $\lvert x \rvert \geq 0$，使得对所有 $x, y \in F$：

1. $\lvert x \rvert = 0$当且仅当$x = 0$；
2. $\lvert xy \rvert = \lvert x \rvert \lvert y \rvert$;
3. $\lvert x + y \rvert \leq \lvert x \rvert + \lvert y \rvert$.

若对所有 $x \neq 0$ 都有 $\lvert x \rvert = 1$，则称它是*平凡的*。若它满足更强的规则 $\lvert x + y \rvert \leq \max(\lvert x \rvert, \lvert y \rvert)$，则称它是**非阿基米德绝对值**。否则称它是*阿基米德绝对值*。
:::

::: lean def:padl-absolute-value
:::

规则2给出 $\lvert 1 \rvert = 1$ 和 $\lvert {-1} \rvert = 1$，所以 $\lvert x - y \rvert$ 是 $F$ 上的距离。对于非阿基米德绝对值，这个距离是超度量。我们经常用到它的一个性质（N3，@prop:ms-p-adic-rules）：
$$ \lvert x + y \rvert = \max(\lvert x \rvert, \lvert y \rvert) \quad \text{if } \lvert x \rvert \neq \lvert y \rvert . $$ {#eq:padl-isosceles}
确实设$\lvert x \rvert > \lvert y \rvert$。则$\lvert x \rvert = \lvert (x + y) - y \rvert \leq \max(\lvert x + y \rvert, \lvert y \rvert)$，且最大值不可能是$\lvert y \rvert$。因此在每一个三角形中，两条最长的边相等，如@fig:padl-triangles所示。在恰好有一个最大项的和中，由这一项决定和的大小。

::: figure fig:padl-triangles {fig=t2-padl-triangles width=0.95}
三个顶点的坐标为$\mathbb{Q}$的三角形，其边长用$5$进距离来计算。每个三角形中，两条最长的边相等。
:::

::: proposition prop:padl-nonarchimedean (整数的判别) {lean="none: Mathlib has no lemma that an absolute value bounded by 1 on the integers satisfies the ultrametric inequality, and the proof is a binomial estimate"}
$F$上的绝对值是非阿基米德的，当且仅当对所有整数$n$有$\lvert n \rvert \leq 1$。这里$n$表示$F$中的元素$n \cdot 1$。
:::

::: proof
如果是非阿基米德的，则$\lvert 1 + \dots + 1 \rvert \leq 1$。反过来，设$\lvert n \rvert \leq 1$对所有整数$n$成立，再设$x, y \in F$和$M = \max(\lvert x \rvert, \lvert y \rvert)$。由二项式公式，对每个$k \geq 1$有
$$ \lvert x + y \rvert^k \leq \sum_{i = 0}^{k} \Bigl\lvert \binom ki \Bigr\rvert \lvert x \rvert^i \lvert y \rvert^{k - i} \leq (k + 1)M^k . $$
我们取$k$次方根，并令$k \to \infty$。则$\sqrt[k]{k + 1} \to 1$，且$\lvert x + y \rvert \leq M$。
:::

## 位点

如果$\lvert x \rvert$是绝对值且$0 < s \leq 1$，那么$\lvert x \rvert^s$也是绝对值，因为$(a + b)^s \leq a^s + b^s$对$a, b \geq 0$成立。对于非阿基米德情形，每一个$s > 0$都是允许的。这些幂给出相同的收敛序列，因此我们不把它们分开计算。

::: definition def:padl-place (等价的绝对值，位点)
两个在$F$上的绝对值称为*等价的*，如果存在$s > 0$，使得对所有$x \in F$都有$\lvert x \rvert_1 = \lvert x \rvert_2^s$。设$K$为一个数域。数域$K$的一个**位点**是$K$上等价的非平凡绝对值的类。
:::

::: lean def:padl-place
:::

::: pitfall pit:padl-square
并非每一个绝对值的幂仍然是绝对值。通常的绝对值的平方违反了规则3，因为$\lvert 1 + 1 \rvert^2 = 4 > 1 + 1$。我们将在@sec:padl-places中遇到这个平方。
:::

::: proposition prop:padl-equivalent (用单位球判定等价)
对于一个域$F$上的两个非平凡绝对值$\lvert x \rvert_1$和$\lvert x \rvert_2$，下列条件等价：

1. 它们是等价的；
2. $F$中的序列按第一个绝对值收敛于$0$，当且仅当它按第二个绝对值收敛于$0$；
3. 对每一个满足$\lvert x \rvert_1 < 1$的$x \in F$，都有$\lvert x \rvert_2 < 1$。
:::

::: lean prop:padl-equivalent
:::

从 1 到 2 的步骤来自定义。从 2 到 3 的步骤用到序列$x, x^2, x^3, \dots$。从 3 到 1 的步骤见@exr:padl-equivalent。

## 有理数的位点

::: theorem thm:padl-ostrowski (奥斯特罗夫斯基)
设$\lvert x \rvert$是$\mathbb{Q}$上的非平凡绝对值。则以下情形中恰有一个成立：

1. 存在$s$，满足$0 < s \leq 1$，且对所有$x \in \mathbb{Q}$有$\lvert x \rvert = \lvert x \rvert_\infty^s$；
2. 存在一个素数$p$和一个$s > 0$，使得对所有$x \in \mathbb{Q}$有$\lvert x \rvert = \lvert x \rvert_p^s$。

所以$\mathbb{Q}$的位点是$\infty$和各个素数。
:::

::: lean thm:padl-ostrowski
:::

这是**奥斯特罗夫斯基定理**。由规则2，只需对正整数$n$找出$\lvert n \rvert$。证明分为两种情况，由@prop:padl-nonarchimedean区分。

::: proof
*情形1：$\lvert n \rvert \leq 1$对所有整数$n$成立。* 那么绝对值是非阿基米德的。集合$\mathfrak{a} = \{n \in \mathbb{Z} : \lvert n \rvert < 1\}$是$\mathbb{Z}$的理想，且不包含$1$。它不是$0$，否则所有非零分数的绝对值都是$1$。若$m, n \notin \mathfrak{a}$，则$\lvert mn \rvert = 1$且$mn \notin \mathfrak{a}$。因此$\mathfrak{a}$是一个非零素理想，且对某个素数$p$有$\mathfrak{a} = p\mathbb{Z}$。现在设$x = p^k\frac ab$，其中整数$a, b$都不被$p$整除。则$\lvert a \rvert = \lvert b \rvert = 1$且$\lvert x \rvert = \lvert p \rvert^k$。结合$\lvert p \rvert = p^{-s}$，这得到$\lvert x \rvert_p^s$。满足$\lvert p \rvert < 1$的素数只有$p$，所以它是唯一的，且$s$也唯一。

*情况2：$\lvert n_0 \rvert > 1$ 对某个整数 $n_0$ 成立。由于 $\lvert {-1} \rvert = 1$，我们可以取 $n_0 > 1$。设 $a, b > 1$ 为整数。我们将 $b^k = c_0 + c_1a + \dots + c_ma^m$ 以 $a$ 为底表示，其中 $0 \leq c_i < a$ 且 $a^m \leq b^k$。因此 $m \leq k\frac{\log b}{\log a}$。根据规则3，$\lvert c_i \rvert \leq c_i < a$。所以
$$ \lvert b \rvert^k \leq (m + 1)\, a \max(1, \lvert a \rvert)^m \leq \Bigl(k\frac{\log b}{\log a} + 1\Bigr)\, a \max(1, \lvert a \rvert)^{k\log b/\log a} . $$
我们取$k$次方根，并令$k \to \infty$。这得到
$$ \lvert b \rvert \leq \max(1, \lvert a \rvert)^{\log b/\log a} . $$ {#eq:padl-compare}
对于$b = n_0$可得，$\lvert a \rvert > 1$对每个整数$a > 1$成立。所以@eq:padl-compare中的最大值总是$\lvert a \rvert$，且$\lvert b \rvert^{1/\log b} \leq \lvert a \rvert^{1/\log a}$。交换$a$与$b$就得到等号。所以对所有$a$有$\lvert a \rvert^{1/\log a} = e^s$，其中$s > 0$为一个常数，且$\lvert a \rvert = a^s$。由$2^s = \lvert 1 + 1 \rvert \leq 2$得$s \leq 1$。由规则2，该公式对所有有理数成立。

这两种情况互斥。
:::

## 乘积公式

对一个有理数，同时看所有位点（@fig:padl-product）。对于$x = \frac{12}{35}$，有
$$ \lvert x \rvert_2 = \tfrac14 , \quad \lvert x \rvert_3 = \tfrac13 , \quad \lvert x \rvert_5 = 5 , \quad \lvert x \rvert_7 = 7 , \quad \lvert x \rvert_\infty = \tfrac{12}{35} , $$
所有其他$\lvert x \rvert_p$都是$1$。这些数的乘积是$\frac{1}{12} \cdot 35 \cdot \frac{12}{35} = 1$。

::: figure fig:padl-product {fig=t2-padl-product width=0.95}
$\frac{12}{35}$在$\mathbb{Q}$各处的取值，用对数尺度表示。右边的条形和左边的条形总长度相同。
:::

::: proposition prop:padl-product (乘积公式)
设$x$为一个非零有理数。则$\lvert x \rvert_p = 1$对所有素数$p$成立，但仅有有限多个例外。
$$ \lvert x \rvert_\infty \cdot \prod_p \lvert x \rvert_p = 1 . $$ {#eq:padl-product}
:::

::: lean prop:padl-product
:::

这就是**乘积公式**。它是$x$的唯一分解的另一种写法（@exr:padl-product）。它说明一个有理数不可能在所有位点都很小。这正是要取精确的幂$\lvert p \rvert_p = p^{-1}$的原因：如果在$\infty$处保留通常的绝对值，那么其他任何指数$s$的选取都会破坏这个公式。

::: check chk:padl-absolute-values
1. 求$x = \frac{18}{25}$在$\mathbb{Q}$各个位点处的$\lvert x \rvert$，并验证乘积公式。
2. 设$\lvert x \rvert$是$\mathbb{Q}$上的绝对值，满足$\lvert 6 \rvert = \frac12$和$\lvert 5 \rvert = 1$。它可能属于哪个位点？能唯一确定吗？
3. 证明：任意有限域上的绝对值都是平凡的。
:::
