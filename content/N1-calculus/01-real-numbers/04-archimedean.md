---
title: 阿基米德性质与有理数的稠密性
---

完备性的一个推论看起来显然，无需证明：自然数在$\mathbb{R}$中没有上界。但有序域的公理本身并不能推出这一点。存在一个有序域，其中一个元素大于所有自然数（@rem:reals-non-archimedean）；在这样的域中，序列$1, \tfrac12, \tfrac13, \dots$不会缩小到0。$\mathbb{R}$中的证明用到了上确界。

::: theorem thm:reals-archimedean (阿基米德性质)
对于每一个实数$x$，都存在一个自然数$n$，使得$n > x$。
:::

::: proof
假设某个$x$未被通过，因此对每一个$n \in \mathbb{N}$都有$n \le x$。那么$\mathbb{N}$是非空且有上界的，由完备性可知它有一个上确界$s$。数$s - 1$小于$s$，所以它不是$\mathbb{N}$的上界，因而存在某个$n \in \mathbb{N}$使得$n > s - 1$成立。于是$n + 1 > s$，且$n + 1$是自然数。这与$s$被选为$\mathbb{N}$的上界相矛盾。
:::

::: lean thm:reals-archimedean
:::

这是$\mathbb{R}$的 **阿基米德性质**。它的通常形式比较两条长度。设$a > 0$和$b$是实数。把该定理用于$x = b / a$，可得一个$n$，满足$n > b/a$，因此$na > b$。无论步长$a$有多短，也不管距离$b$有多远，只要步数足够多，这些长度为$a$的步就会超过$b$。阿基米德曾把这个规律用于长度和面积，@fig:reals-archimedes画出了它。

::: figure fig:reals-archimedes {fig=n1-archimedes width=1}
阿基米德性质。从0出发，把长度为$a = 0.7$的步首尾相接，会越过点$b = 4.5$：走六步到达$4.2 < b$，第七步到达$4.9 > b$。
:::

分析中最常用的形式，是$a = \varepsilon$和$b = 1$取这样数值的情形。

::: corollary cor:reals-one-over-n (小的倒数)
对每一个$\varepsilon > 0$，都存在一个自然数$n \ge 1$，使得$1/n < \varepsilon$成立。那么$1/m < \varepsilon$对每一个$m \ge n$也成立。
:::

::: proof
@thm:reals-archimedean给出$n$，满足$n > 1/\varepsilon$；又有$n \ge 1$，因为$1/\varepsilon > 0$。@prop:reals-order-rules的第5部分把$n > 1/\varepsilon$变成$1/n < \varepsilon$。当$m \ge n$时，我们得到$1/m \le 1/n < \varepsilon$。
:::

当$\varepsilon = 0.003$时，我们需要$n > 1/0.003 = 333.3$，所以$n = 334$可以，更大的$n$也可以。这个推论完成了@ex:reals-sup-examples中的第2项：$\sup \{1 - 1/n\} = 1$。

## 整数部分

::: definition def:reals-integer-part (整数部分)
实数$x$的**整数部分**是满足$k \le x$的最大整数$k$。记作$\lfloor x \rfloor$。它是唯一满足下列条件的整数：
$$ \lfloor x \rfloor \le x < \lfloor x \rfloor + 1 . $$
:::

所以 $\lfloor 2.7 \rfloor = 2$、$\lfloor 5 \rfloor = 5$ 和 $\lfloor -2.7 \rfloor = -3$。在数轴上，$\lfloor x \rfloor$是包含 $x$ 的那个单位区间的左端整数。

需要先证明这样的最大整数存在。集合$K = \{ k \in \mathbb{Z} : k \le x \}$有上界$x$。它非空：由@thm:reals-archimedean，存在某个$m \in \mathbb{N}$满足$m > -x$，于是$-m \in K$。非空且有上界的整数集合有最大元素；这可由F1第7章中$\mathbb{N}$的良序性推出。设$k$是$K$的最大元素，则$k \le x$，且$k + 1 \notin K$，所以$x < k + 1$。具有这一性质的两个整数$k$和$k'$满足$\lvert k - k' \rvert < 1$，所以它们相等。

## 实数之间的有理数

有理数之间有间隙，但它们在$\mathbb{R}$中处处都有：每个正长度的区间，无论多短，都含有一个有理数。

::: definition def:reals-dense (稠密集)
若对任意实数$x < y$，都存在$d \in D$，使得$x < d < y$，则$\mathbb{R}$的子集$D$在$\mathbb{R}$中**稠密**。
:::

::: theorem thm:reals-rationals-dense (有理数的稠密性)
集合$\mathbb{Q}$在$\mathbb{R}$中是稠密的：对任意实数$x < y$，都存在有理数$q$使得$x < q < y$成立。
:::

::: proof
这个想法是步长为$1/n$的网格，其精细程度高于间隙$y - x$。由@cor:reals-one-over-n可知，存在一个$n \ge 1$，具有$1/n < y - x$，即$nx + 1 < ny$。设$m = \lfloor nx \rfloor + 1$。则$m - 1 \le nx < m$，所以
$$ nx < m \le nx + 1 < ny . $$
除以$n$：$x < m/n < y$。所以$q = m/n$成立。
:::

@fig:reals-rational-between画出了这个证明。网格点$m/n$彼此相距$1/n$，从$x$到$y$的距离大于$1/n$，所以网格点不可能一步跨过去。

::: figure fig:reals-rational-between {fig=n1-rational-between width=1}
介于$x = 0.41$与$y = 0.58$之间的有理数。差距为$0.17 > 1/6$，因此步长为$1/6$的网格中包含一个点。$x$右侧的第一个网格点是$m/n = 3/6 = 1/2$。
:::

::: example ex:reals-rational-between (短区间里的有理数)
设 $x = 0.71$ 和 $y = 0.74$。它们的距离是 $0.03$，并且 $1/34 \approx 0.0294 < 0.03$，因此 $n = 34$ 可用。于是 $nx = 24.14$，$m = \lfloor 24.14 \rfloor + 1 = 25$，$q = 25/34 \approx 0.7353$，它介于 $0.71$ 与 $0.74$ 之间。更小的分母也许也可以（此处 $3/4$ 不行，$5/7 \approx 0.714$ 可以）；这个证明只给出一个有理数，不一定是最简单的。
:::

再将该定理应用于$x < q$和$q < y$。这会得到两个新的有理数，依此类推，因此每一个正长度的区间都包含无穷多个有理数。@exr:reals-irrationals-dense表明无理数也具有稠密性。

::: remark rem:reals-non-archimedean (一个不满足阿基米德性质的有序域)
设$F$为所有实系数多项式之比$p(t)/q(t)$组成的集合，$q \neq 0$。当$p$与$q$的首项系数同号时，称这个分数为正。按这个顺序，$F$是有序域，且$t - n$对每个$n \in \mathbb{N}$都是正的，所以$t > n$对所有$n$成立。在$F$中，自然数有上界$t$，且$1/t$是正数，小于每个$1/n$。所以$F$是有序域，其中@thm:reals-archimedean不成立，并且由上面的证明，它不是完备的。@exr:reals-rational-functions检查了细节。
:::

::: check chk:archimedean
1. 求最小的$n$，满足$1/n < 0.0007$。
2. 计算 $\lfloor -0.5 \rfloor$、$\lfloor 7 \rfloor$ 和 $\lfloor 10/3 \rfloor$。
3. 依照@thm:reals-rationals-dense的证明来推导$x = 0.2$和$y = 0.25$。它能得出哪些$n$和$m$？
:::
