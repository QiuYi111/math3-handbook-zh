---
title: $\sqrt p$有多大？
---

假设$2$-进绝对值可以延拓到$\mathbb{Q}_2(\sqrt2)$。我们已经知道，那时$\lvert \sqrt2 \rvert = 2^{-1/2}$。$\lvert 1 + \sqrt2 \rvert$是什么？$\mathbb{Q}_2$中没有任何$1 + \sqrt2$的幂次能决定这一点。但有一个乘积：
$$ (1 + \sqrt2)(1 - \sqrt2) = -1 . $$
这个域有自同构 $\sigma: \sqrt2 \mapsto -\sqrt2$。如果某个元素在 $\sigma$ 下大小不变，则 $\lvert 1 + \sqrt2 \rvert^2 = \lvert -1 \rvert = 1$，因此 $\lvert 1 + \sqrt2 \rvert = 1$。同样地，$(2 + \sqrt2)(2 - \sqrt2) = 2$ 给出 $\lvert 2 + \sqrt2 \rvert = 2^{-1/2}$。

一般地，这个想法给出公式
$$ \lvert a + b\sqrt2 \rvert = \lvert a^2 - 2b^2 \rvert^{1/2} , \qquad a, b \in \mathbb{Q}_2 . $$ {#eq:lext-quadratic}
这是绝对值吗？乘法法则成立，因为范数是乘性的。三角不等式在公式中并不明显。这里我们可以手动证明。$a^2$的赋值是偶数，$2b^2$的赋值是奇数。所以这两个数大小不同，且
$$ \lvert a + b\sqrt2 \rvert = \max(\lvert a \rvert, \; 2^{-1/2}\lvert b \rvert) . $$
这个函数甚至满足强三角不等式。

::: pitfall pit:lext-formula (这个公式要求域是完备的)
取相同的公式，用于域$\mathbb{Q}(\sqrt2)$和$\mathbb{Q}$的$7$-进绝对值。此时$3 + \sqrt2$和$3 - \sqrt2$的范数都是$7$，所以它们的大小会是$7^{-1/2} < 1$。而它们的和$6$的大小是$1$。所以这个公式不能给出一个绝对值。原因是$\mathbb{Q}(\sqrt2)$有两个绝对值延拓了$7$-进绝对值，而这个公式把它们混淆了。
:::

于是，对于完备域$K$的有限扩张$L$，我们有两个问题。

1. 范数公式是否总是给出绝对值？
2. 它是否是唯一延拓$K$的绝对值的绝对值？

我们先回答第二个问题（@sec:lext-norms）。解答只用到$L$是完备域上的有限维向量空间这一事实。第一个问题需要用到 Hensel 引理（@sec:lext-extension）。

::: check chk:lext-opening
1. 计算$\lvert 1 + \sqrt3 \rvert$和$\lvert 3 + \sqrt3 \rvert$在$\mathbb{Q}_2(\sqrt3)$中的大小，如果大小在$\sqrt3 \mapsto -\sqrt3$下不变。
2. 哪些形如$a + b\sqrt2$的元素，其中$a, b \in \mathbb{Q}_2$，大小至多为$1$？
3. 数$2$是$\mathbb{Z}_7$中的平方。这如何给出$\mathbb{Q}(\sqrt2)$上延拓$7$-进绝对值的两个绝对值？
:::
