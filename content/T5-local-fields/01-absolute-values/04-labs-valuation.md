---
title: 赋值
---

## 从大小到序

设$K$为一个非阿基米德赋值域。@sec:labs-opening中的序相加，正对应大小的相乘。我们用对数回到这些序。我们固定一个数$c > 1$，并设
$$ v(x) = -\log_c \lvert x \rvert \quad (x \neq 0), \qquad v(0) = \infty , \qquad \text{so} \quad \lvert x \rvert = c^{-v(x)} . $$ {#eq:labs-valuation}
$\lvert x \rvert$的规则变为
$$ v(xy) = v(x) + v(y) , \qquad v(x + y) \geq \min(v(x), v(y)) , $$ {#eq:labs-valuation-rules}
在第二个规则中，当且仅当$v(x) \neq v(y)$时取等号。因此$v$在@def:dede-valuation的意义上是一个赋值，其值为实数。反之，每一个具有实数值的赋值都通过@eq:labs-valuation给出一个非阿基米德绝对值。另一个基$c$将$v$乘以一个正常数。等价的绝对值也做同样的事。因此，非阿基米德处等同于一个具有实数值的赋值$v \neq 0$，仅相差一个正因子。

::: pitfall pit:labs-sign (序大意味着值小)
估值很大的数很小：$v_2(1024) = 10$和$\lvert 1024 \rvert_2 = \frac{1}{1024}$。单位圆盘是$v(x) \geq 0$，函数的零点是其估值为正的点。
:::

## 环、理想与剩余域

单位圆盘$K$是一个环，因为大小相乘，且和的大小至多等于其各项中最大大小。我们设
$$ \mathcal{O}_K = \{x \in K : \lvert x \rvert \leq 1\} , \qquad \mathfrak{m}_K = \{x \in K : \lvert x \rvert < 1\} . $$ {#eq:labs-ring}
由@prop:dede-value-group可知，第一个集合是$K$的赋值环：对每个$x \neq 0$，它包含$x$或$x^{-1}$。它是一个局部环，极大理想为$\mathfrak{m}_K$，它的单位是大小等于$1$的元素。环、理想和单位元是$v$（@fig:labs-same-ring）中的层次。

::: figure fig:labs-same-ring {fig=t5-labs-same-ring width=0.85}
赋值$v$的层次，其取值是$\mathbb{Z}$。圆盘$v \geq 0$是环$\mathcal{O}_K$，圆盘$v \geq 1$是理想$\mathfrak{m}_K$。两者之间的带状区域包含单位元$v = 0$。
:::

::: definition def:labs-residue-field (剩余域)
设$K$为一个非阿基米德赋值域。环$\mathcal{O}_K$是$K$的赋值环。域$k = \mathcal{O}_K/\mathfrak{m}_K$是赋值域$K$的**剩余域**。我们记$\bar x \in k$为$x \in \mathcal{O}_K$的类。
:::

::: lean def:labs-residue-field
:::

对于平凡绝对值 $\mathcal{O}_K = K$，$\mathfrak{m}_K = 0$ 和 $k = K$。

::: example ex:labs-residue-fields (三个剩余域)
- 设$K = \mathbb{Q}$，赋予$\lvert x \rvert_p$。则$\mathcal{O}_K$由分数$\frac ab$构成，其中$p \nmid b$。映射$\mathcal{O}_K \to \mathbb{F}_p$，$\frac ab \mapsto \bar a\bar b^{-1}$，是满射，其核为$\mathfrak{m}_K$。因此$k = \mathbb{F}_p$。对于$p = 5$，$\frac 23$的类是$2 \cdot 2 = 4$，因为$\frac13 \equiv 2 \pmod 5$。
- 设$K = \mathbb{Q}_p$。同样$k = \mathbb{F}_p$。完备化不增加新的剩余类，因为每个$x \in \mathbb{Q}_p$都有一个有理数与它的距离小于$1$。
- 设$K = k((t))$，其中$k$是任意域，且$\lvert f \rvert = c^{-\operatorname{ord}_0(f)}$。则$\mathcal{O}_K = k[[t]]$，映射$f \mapsto f(0)$表明剩余域是$k$。
:::

两个元素$x, y \in \mathcal{O}_K$在$k$中属于同一类，当且仅当$\lvert x - y \rvert < 1$。所以闭单位圆盘是开单位圆盘的不相交并，每个$k$中的元素对应一个开单位圆盘。这就解释了@fig:labs-tree中的数字三，也解释了@ex:labs-triangles中缺失的三角形。若$\mathbb{Q}_2$中的三个点两两距离相等，我们可以乘以$2$的某个幂，把其中一个点移到$0$。于是这三个点都在$\mathbb{Z}_2$中，两两距离都是$1$，且分属模$2$的三个不同类。但这样的类只有两个。

如果$K$的特征是$p > 0$，则$p = 0$在$\mathcal{O}_K$中成立，从而也在$k$中成立。如果$K$的特征是$0$，那么对$k$来说，$0$和$p$都有可能。情形$\mathbb{Q}_p$，即$K$等于$0$、而$k$等于$p$，称为*混合特征*。

## 离散或稠密

$\lvert K^\times \rvert = \{\lvert x \rvert : x \in K^\times\}$构成正实数的一个子群。在$-\log_c$下，它成为值群$v(K^\times) \subseteq \mathbb{R}$。我们对两者都使用“值群”这一术语。$\mathbb{R}$的子群分为两类。

::: proposition prop:labs-value-group (离散或稠密)
设$\Gamma \subseteq \mathbb{R}$是加法群的一个子群。则要么$\Gamma = a\mathbb{Z}$对唯一的$a \geq 0$成立，要么$\Gamma$在$\mathbb{R}$中稠密。
:::

::: proof
设$\Gamma \neq 0$。则$\Gamma$含有正元素。令$a \geq 0$为它们取下确界。

设 $a > 0$。若 $a \notin \Gamma$，则在 $a$ 与 $2a$ 之间存在 $\Gamma$ 的两个不同元素，因为 $a$ 是下确界且不能取到。它们的差是位于 $0$ 与 $a$ 之间的 $\Gamma$ 元素，矛盾。因此 $a \in \Gamma$。对 $\gamma \in \Gamma$，我们选取 $n \in \mathbb{Z}$，使 $0 \leq \gamma - na < a$ 成立。这个差属于 $\Gamma$，所以它是 $0$。因此 $\Gamma = a\mathbb{Z}$。数 $a$ 是最小正元素，所以它是唯一的，而 $a\mathbb{Z}$ 不是稠密的。

设 $a = 0$。对每个 $\varepsilon > 0$，存在 $\gamma \in \Gamma$ 使 $0 < \gamma < \varepsilon$ 成立。$\gamma$ 的倍数与每个长度为 $\varepsilon$ 的区间相交。因此 $\Gamma$ 是稠密的。
:::

::: lean prop:labs-value-group
:::

若绝对值非平凡且满足 $v(K^\times) = a\mathbb{Z}$ 与 $a > 0$，则称该绝对值为*离散*的。此时可以通过选择常数因子，使值群为 $\mathbb{Z}$。这个经过归一化的赋值是一个离散赋值，我们记作 $v_K$。满足 $v_K(\pi) = 1$ 的元素 $\pi$ 称为一致化元。每个 $x \in K^\times$ 都能写成 $x = \pi^nu$，其中 $n = v_K(x)$ 且 $\lvert u \rvert = 1$。环 $\mathcal{O}_K$ 是离散赋值环，它的非零理想都是 $\pi^n\mathcal{O}_K$ 的形式，其中 $n \geq 0$。

若值群是稠密的，则不存在一致化元。

::: example ex:labs-dense (稠密的值群)
设 $k$ 是一个域，且 $t_0 = t$。对每个 $n \geq 0$，我们添入一个平方根，即 $t_{n + 1}^2 = t_n$。域 $K$ 是域 $k(t_0) \subset k(t_1) \subset k(t_2) \subset \cdots$ 的并。在 $k(t_n)$ 上，令 $w_n(f)$ 为 $f$ 在 $t_n = 0$ 处的阶再除以 $2^n$。由于 $t_n = t_{n + 1}^2$，$t_{n + 1} = 0$ 处的阶是 $t_n = 0$ 处阶的两倍。因此 $w_{n + 1}(f) = w_n(f)$ 对 $f \in k(t_n)$ 成立，并且我们得到 $K$ 上的一个赋值 $v$。它的值群是所有分母为 $2$ 的幂的分数构成的集合，这个集合在 $\mathbb{R}$ 中是稠密的。剩余域是 $k$。在这个域中有 $\mathfrak{m}_K = \mathfrak{m}_K^2$，因为 $t_n = t_{n + 1} \cdot t_{n + 1}$，且当 $n$ 足够大时，$\mathfrak{m}_K$ 的每个元素都能被 $t_n$ 整除。
:::

对于非平凡的绝对值，理想 $\mathfrak{m}_K$ 是主理想，当且仅当该绝对值是离散的。若 $\mathfrak{m}_K = \pi\mathcal{O}_K$，则 $\lvert \pi \rvert$ 是小于 $1$ 的最大大小，并且 $\pi \neq 0$。因此值群不是稠密的。反方向已在上文说明。

## 位是一个环

非阿基米德位给出一个赋值环，且不会丢失信息。

::: proposition prop:labs-same-ring (由环决定)
设 $\lvert x \rvert_1$ 和 $\lvert x \rvert_2$ 是域 $K$ 上的非阿基米德绝对值，对应的赋值环分别为 $\mathcal{O}_1$ 和 $\mathcal{O}_2$。

1. 若 $\mathcal{O}_1 \subseteq \mathcal{O}_2$ 且 $\mathcal{O}_2 \neq K$，则这两个绝对值等价，并且 $\mathcal{O}_1 = \mathcal{O}_2$。
2. 这两个绝对值等价，当且仅当 $\mathcal{O}_1 = \mathcal{O}_2$。
:::

::: proof
1. 这两个绝对值都是非平凡的，因为两个环都不是 $K$。设 $\lvert x \rvert_2 < 1$ 且 $x \neq 0$。则 $\lvert x^{-1} \rvert_2 > 1$，所以 $x^{-1} \notin \mathcal{O}_2$。因此 $x^{-1} \notin \mathcal{O}_1$，这意味着 $\lvert x \rvert_1 < 1$。因此 @prop:padl-equivalent 的第 3 部分在互换两个绝对值后成立。所以它们等价。$\lvert x \rvert$ 的幂具有相同的单位圆盘，所以两个环相等。

2. 我们已经看到，等价的绝对值有相同的环。反之，设 $\mathcal{O}_1 = \mathcal{O}_2$。若这个环不是 $K$，则使用第 1 部分。若它是 $K$，则对一切 $x \neq 0$ 都有 $\lvert x \rvert \leq 1$ 和 $\lvert x^{-1} \rvert \leq 1$。因此两个绝对值都是平凡的，并且相等。
:::

::: lean prop:labs-same-ring
:::

第 1 部分说明，没有其他这种环位于 $\mathcal{O}_1$ 与 $K$ 之间。事实上，根本没有任何环严格位于 $\mathcal{O}_K$ 与 $K$ 之间。设 $R \subseteq K$ 是包含 $\mathcal{O}_K$ 和一个额外元素 $y$ 的环，于是 $\lvert y \rvert > 1$。对每个 $x \in K$，存在 $n$ 使 $\lvert x \rvert \leq \lvert y \rvert^n$ 成立。所以 $xy^{-n} \in \mathcal{O}_K$ 且 $x \in R$。我们在 @exr:labs-rank-two 中利用这一点，找出不由任何绝对值给出的赋值环。

因此，一个非阿基米德位有三种描述：一个绝对值等价类、一个差一个常数因子的实赋值，以及一个赋值环。

::: check chk:labs-valuation
1. 设 $K = \mathbb{Q}$，且 $v = v_3$。在 $\frac{9}{5}$、$\frac{5}{9}$、$\frac{10}{7}$ 中，哪些在 $\mathcal{O}_K$ 中，哪些在 $\mathfrak{m}_K$ 中，哪些是单位？求 $\frac{10}{7}$ 在 $\mathbb{F}_3$ 中的类。
2. 一个赋值域的值群中既包含大小 $\frac12$，又包含大小 $\frac13$。这个绝对值是离散的吗？
3. 设 $\lvert x \rvert_1 = \lvert x \rvert_5$ 和 $\lvert x \rvert_2 = \lvert x \rvert_5^2$ 定义在 $\mathbb{Q}$ 上。比较它们的赋值环和归一化赋值。
:::
