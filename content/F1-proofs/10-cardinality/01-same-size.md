---
title: 一样多
---

不数数，怎么检查大厅里的椅子数是否等于人数？让每个人坐下。如果每个人都有椅子，且没有空椅子，那么人数和椅子数就一样多。这样比较两个集合时，只需把元素两两配对，不用计数。这种配对是从人员集合到椅子集合的双射。这个想法也适用于无限集合，尽管无限集合无法计数。

## 等势集合

::: definition def:equinumerous (等势集合)
如果存在双射$f \colon A \to B$，就称两个集合$A$和$B$**等势**，或说它们大小相同。记作$A \approx B$。
:::

要证明$A \approx B$，找一个函数$f \colon A \to B$，证明它既是单射又是满射。通常更容易找一个函数$g \colon B \to A$，验证$g \circ f = \operatorname{id}_A$和$f \circ g = \operatorname{id}_B$；由@thm:bijective-iff-inverse可知$f$是双射。要证明$A \not\approx B$，必须说明从$A$到$B$没有双射。只找出一个不是双射的函数，不能证明什么。

::: example ex:card-small-sets (有限例子)
1. 由双射$a \mapsto 1$、$b \mapsto 2$、$c \mapsto 3$，得$\{a, b, c\} \approx \{1, 2, 3\}$。这两个集合之间有$3 \cdot 2 \cdot 1 = 6$个双射，但有一个就够了。
2. $\{1, 2, 3\} \not\approx \{1, 2\}$。从$\{1, 2, 3\}$到$\{1, 2\}$的任一函数都会让两个元素取到相同的值，所以它不是单射。@sec:finite-sets一般性地证明了这类结论。
3. 由空函数可得$\varnothing \approx \varnothing$，而$\varnothing \not\approx \{1\}$，因为从$\{1\}$到$\varnothing$没有函数。
:::

::: example ex:card-hilbert-hotel (用符号表示酒店)
设$P = \{1, 2, 3, \dots\}$是正整数集合。希尔伯特酒店的第一步是函数$s \colon P \to P \setminus \{1\}$，$s(n) = n + 1$。它是单射，因为由$n + 1 = n' + 1$可得$n = n'$。它是满射，因为每个$m \geq 2$都可写成$s(m - 1)$，其中$m - 1 \in P$。所以$P \approx P \setminus \{1\}$。集合$P$和它去掉一个元素后的部分一样大。
:::

::: example ex:card-even-numbers (偶数)
设$E = \{0, 2, 4, \dots\}$为自然数中的偶数集合。函数$d \colon \mathbb{N} \to E$，$d(n) = 2n$，是双射：它的逆函数是$m \mapsto m / 2$，把$E$映到$\mathbb{N}$。所以$\mathbb{N} \approx E$，尽管$E$不包含任何奇数。
:::

::: example ex:card-integers (整数集合)
按顺序$0, 1, -1, 2, -2, 3, -3, \dots$列出整数。每个整数在列表中的位置给出函数$z \colon \mathbb{N} \to \mathbb{Z}$。
$$ z(n) = \begin{cases} n/2 & \text{if } n \text{ is even}, \\ -(n + 1)/2 & \text{if } n \text{ is odd}. \end{cases} $$
所以$z(0) = 0$，$z(1) = -1$，$z(2) = 1$，$z(3) = -2$，$z(4) = 2$。偶数对应非负整数$\geq 0$，奇数对应负整数。在两部分上，$z$都是线性函数，且有反函数：$k \geq 0$时是$k \mapsto 2k$，$k < 0$时是$k \mapsto -2k - 1$。它们合起来就是$z$的反函数，所以$z$是双射，且$\mathbb{N} \approx \mathbb{Z}$。
:::

在每个例子中，无限集合都与自己的一个真子集一样大。有限集合不会这样，正如@sec:finite-sets所证明的。这是本主题的第一个意外之处。

## 区间与实数轴

实数集合之间的双射可以改变区间的长度，甚至能把有界区间拉伸到整条实数轴。

::: example ex:card-intervals (两个区间)
设$a < b$和$c < d$为实数。函数$f(x) = c + \frac{d - c}{b - a}(x - a)$是线性函数，满足$f(a) = c$和$f(b) = d$。它单调递增，把$(a, b)$映到$(c, d)$上，其反函数为$y \mapsto a + \frac{b - a}{d - c}(y - c)$。所以任意两个开区间都等势。例如，$(0, 1) \approx (-1, 1)$由$x \mapsto 2x - 1$给出，$(0, 1) \approx (0, 100)$由$x \mapsto 100x$给出。
:::

::: example ex:card-interval-line (区间与实数轴)
函数$k \colon \mathbb{R} \to (-1, 1)$，$k(t) = \frac{t}{1 + \lvert t \rvert}$，是双射。首先，$\lvert k(t) \rvert = \frac{\lvert t \rvert}{1 + \lvert t \rvert} < 1$，所以$k(t)$属于$(-1, 1)$。其次，令$h \colon (-1, 1) \to \mathbb{R}$，$h(s) = \frac{s}{1 - \lvert s \rvert}$，其中$\lvert s \rvert < 1$，所以该式有定义。由$1 - \lvert k(t) \rvert = \frac{1}{1 + \lvert t \rvert}$，得到
$$ h(k(t)) = \frac{t}{1 + \lvert t \rvert} \cdot (1 + \lvert t \rvert) = t . $$
同样地，$1 + \lvert h(s) \rvert = \frac{1}{1 - \lvert s \rvert}$，所以$k(h(s)) = s$。因此，$h$是$k$的逆映射，且$\mathbb{R} \approx (-1, 1)$。由@ex:card-intervals可知，直线$\mathbb{R}$与每个开区间大小相同。
:::

@fig:interval-to-line给出了从$(-1, 1)$到$\mathbb{R}$的一个不同的双射图示。将区间弯成半圆，并从圆心向直线投影。区间两端附近的点会沿直线延伸得很远。

::: figure fig:interval-to-line {fig=f1-interval-to-line width=0.8}
从$(-1, 1)$到$\mathbb{R}$的双射，可以通过投影得到。把点$s$向下投影到以$C = (0, 1)$为圆心、半径为1的下半圆上，得到点$P$。从$C$出发、经过$P$的射线与直线相交于点$s / \sqrt{1 - s^2}$。直线上的每个点恰好被“击中”一次。
:::

## 大小相同是一种等价关系

::: proposition prop:card-equinumerous-equivalence (等势是一种等价关系)
对于任意集合$A$、$B$和$C$：

1. $A \approx A$;
2. 如果$A \approx B$，那么$B \approx A$；
3. 如果$A \approx B$且$B \approx C$，那么$A \approx C$。
:::

::: proof
1. 恒等映射$\operatorname{id}_A$是从$A$到$A$的双射。
2. 设$f \colon A \to B$是双射。由@thm:bijective-iff-inverse可知，它有逆映射$f^{-1} \colon B \to A$，且$f^{-1}$是双射，因为$f$是它的逆映射。
3. 设$f \colon A \to B$和$g \colon B \to C$是双射。由@cor:fun-comp-bijective可知，$g \circ f \colon A \to C$是双射。
:::

::: lean prop:card-equinumerous-equivalence
:::

该命题说明，$\approx$具有等价关系的三个性质（@def:equivalence-relation）。唯一的区别是：$\approx$不是定义在某个给定集合上的关系，因为不存在包含一切集合的集合（@thm:russell）。实际上，该命题让你可以分步构造双射。在@ex:card-intervals和@ex:card-interval-line中，我们找到了$(0, 1) \approx (-1, 1)$和$(-1, 1) \approx \mathbb{R}$，因此复合映射$t \mapsto h(2t - 1)$说明$(0, 1) \approx \mathbb{R}$。

::: pitfall pit:card-one-map
要证明$A \not\approx B$，只找到一个从$A$到$B$的、不是双射的函数是不够的。函数$n \mapsto n + 1$从$\mathbb{N}$到$\mathbb{N}$是单射而不是满射，但恒等映射说明了$\mathbb{N} \approx \mathbb{N}$。你必须证明不存在双射，而这个证明需要讨论所有函数，就像在@thm:no-injection-succ和@thm:cantor-diagonal中那样。
:::

::: pitfall pit:card-proper-subset
对于有限集，真子集的元素更少。对于无限集，这条规则不成立：$E \subsetneq \mathbb{N}$，但在@ex:card-even-numbers中，$E \approx \mathbb{N}$。关于无限集的证明不能使用“部分小于整体”的说法。
:::

::: check chk:card-same-size
1. 从$\{1, 2, 3, \dots\}$到$\mathbb{N}$构造一个双射。
2. 给出一个从$(0, 1)$到$(3, 7)$的双射，并给出它的逆映射。
3. 计算@ex:card-interval-line中各函数的$k(3)$和$h(-\frac12)$。
:::
