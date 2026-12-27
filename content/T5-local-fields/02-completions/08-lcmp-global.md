---
title: 局部域从何而来
---

## $e$与$f$的上界

设$L$是$K$的次数为$n$的有限扩张，并带有非阿基米德绝对值，把该绝对值限制在$K$上。有两个数用来比较这两个域。第一个是$e$，即$\lvert K^\times \rvert$在$\lvert L^\times \rvert$中的指数。$K$的剩余域$k$是$L$的剩余域$\ell$的子域，第二个数是$f$，即$\ell$在$k$上的次数。此时这两个数都可能是无限的。

::: lemma lem:lcmp-ef-bound (上界 $ef \leq n$) {lean="none: the proof is long and is left to a later pass"}
设$L$是$K$的次数为$n$的有限扩张，带有非阿基米德绝对值，并设$e$和$f$如上。则$ef \leq n$。特别地，$e$和$f$都是有限的。
:::

::: proof
设$x_1, \ldots, x_r \in \mathcal{O}_L$在$\ell$中的剩余类在$k$上线性无关。设$y_1, \ldots, y_s \in L^\times$的绝对值分别落在$\lvert K^\times \rvert$的不同陪集中。我们证明这$rs$个乘积$x_iy_j$在$K$上线性无关。于是$rs \leq n$，这就证明了结论。

首先设$a_1, \ldots, a_r \in K$，且不全为0。我们断言$\lvert \sum a_ix_i \rvert = \max_i \lvert a_i \rvert$。用绝对值最大的一个$a_i$去除。于是所有$a_i$都在$\mathcal{O}_K$中，并且其中一个等于1。$\sum a_ix_i$在$\ell$中的类是这些线性无关元素的线性组合，其中一个系数为1，所以它不为0。因此$\lvert \sum a_ix_i \rvert = 1$。

现在设$z = \sum_j \bigl( \sum_i a_{ij}x_i \bigr) y_j$，其中$a_{ij} \in K$不全为0。由前面的断言，每个不为0的项，其绝对值都是$\lvert a \rvert \lvert y_j \rvert$，其中$a \in K^\times$。对于不同的$j$，这些值落在不同的陪集中，所以是互不相同的数。因此恰有一项的绝对值最大，于是$z \neq 0$。
:::

对于$K = \mathbb{Q}$和数域$L$，$e$和$f$分别是某个素理想的分歧指数和剩余次数。这个界可以是严格的：对于$\mathbb{Q}(i)$以及5上的一个位，我们有$e = f = 1$和$n = 2$。5上的两个位共享这个次数。第5章证明$L$总至少有一个延拓$K$上绝对值的绝对值，并统计它们的个数。

::: corollary cor:lcmp-discrete-extension (离散赋值与有限剩余域) {lean="none: the proof needs the bound ef at most n, which this library has not stated yet"}
设$L$和$K$如引理所述。若$K$有离散赋值，则$L$也有离散赋值。若$K$的剩余域是有限的，则$L$的剩余域也是有限的。
:::

::: proof
设$c < 1$生成$\lvert K^\times \rvert$。对于$y \in L^\times$，幂$\lvert y \rvert^e$属于$\lvert K^\times \rvert$，所以$\lvert y \rvert$属于由$c^{1/e}$生成的群。无限循环群的子群若不是平凡子群，就是无限循环群。第二个结论成立，因为$f$是有限的。
:::

## 整体域

::: definition def:lcmp-global-field (整体域)
**整体域**是数域，或者是有限域$\mathbb{F}_q$的域$\mathbb{F}_q(t)$的有限扩张。
:::

::: lean def:lcmp-global-field
:::

::: proposition prop:lcmp-global (整体域的完备化) {lean="none: the proof needs the finiteness of the residue fields of a global field, which this library has not stated yet"}
设$F$是一个整体域，带有非平凡的非阿基米德绝对值。则$F$的完备化是一个局部域。
:::

::: proof
若$F$是数域，则令$F_0 = \mathbb{Q}$，否则令$F_0 = \mathbb{F}_q(t)$。首先，绝对值在$F_0$上是非平凡的。假设它在那上面是平凡的。每个满足$x \neq 0$的$x \in F$都满足$x^n = -(c_{n - 1}x^{n - 1} + \cdots + c_0)$，其中$n \geq 1$和$c_i \in F_0$。若$\lvert x \rvert > 1$，则左边大于右边每一项，矛盾。对$x^{-1}$同理。所以对所有$x \neq 0$有$\lvert x \rvert = 1$，且$F$的绝对值是平凡的。

在$\mathbb{Q}$上，由@thm:padl-ostrowski知，该绝对值等价于某个$p$-进绝对值。它的赋值是离散的，剩余域是$\mathbb{F}_p$。在$\mathbb{F}_q(t)$上，它在有限域$\mathbb{F}_q$上是平凡的。所以由@thm:labs-rational-places知，它对应一个首一不可约多项式$P$或无穷远点。它的赋值是离散的，剩余域是$\mathbb{F}_q[t]/(P)$或$\mathbb{F}_q$，都是有限域。

由@cor:lcmp-discrete-extension知，$F$具有离散赋值及有限剩余域。由@prop:lcmp-invariants知，其完备化也具有这些性质，并且是完备的。
:::

@fig:lcmp-global将两个最简单的情况并列放置。每一个全局域$F$周围都有局部域$F_v$，对应每一个非阿基米德点。数域也具有阿基米德完备化，而$\mathbb{F}_q(t)$的扩张则没有（@prop:labs-characteristic-p）。反之，每一个局部域都是某个全局域的完备化。第4章在特征$p$的情况下说明了这一点，第5章在特征为0的情况下说明了这一点。

::: figure fig:lcmp-global {fig=t5-lcmp-global width=0.95}
(a) $\mathbb{Q}$及其完备化，每个素数和$\mathbb{R}$各对应一个。 (b) $\mathbb{F}_2(t)$及其在四个1次和2次位处的完备化，其中含$P = t^2 + t + 1$。每一行以该位的名字结尾，省略号表示其他所有位。域右边的数字是其剩余域元素的个数$q$。在(b)中，无穷远位与其他位是同一类型的。
:::

::: example ex:lcmp-gauss-completions ($\mathbb{Q}(i)$和$\mathbb{F}_3(\sqrt t)$的完备化)
设$w$是$F = \mathbb{Q}(i)$上位于素数$p$之上的一个位。对于$p = 2$，有$2 = -i(1 + i)^2$，所以$e = 2$和$f = 1$，且$1 + i$是$F_w$的素元。数码为0和1。对于$p = 3$，剩余域包含$-1$的平方根，所以$f = 2$和$e = 1$。素元是3，数码是满足$a, b \in \{0, 1, 2\}$的九个数字$a + bi$。

对于$p = 5$，有$e = f = 1$。于是5是$F_w$的素元，而$0, 1, 2, 3, 4$是数码。由@thm:lcmp-expansion知，$F_w$中的每个元素都是级数$\sum s_i5^i$，它是$\mathbb{Q}_5$的元素。所以$F_w = \mathbb{Q}_5$，如@ex:lcmp-gaussian所示。这个论证是普遍的：若$e = f = 1$，则$F_w$是$F_0$的完备化。

域$\mathbb{F}_3(\sqrt t)$是$s = \sqrt t$的有理函数域。在$\mathbb{F}_3(t)$的位$t$之上，它有位$s$，且$s^2 = t$，所以$e = 2$。其完备化是$\mathbb{F}_3((s))$，它是$\mathbb{F}_3((t))$的2次扩张。
:::

::: check chk:lcmp-global
1. 设$L = \mathbb{Q}(\sqrt[3]{2})$，并在$L$上取一个延拓2-进绝对值的绝对值。证明$e = 3$和$f = 1$。
2. 为什么$\mathbb{Q}(t)$不是整体域？给出它的一个不是局部紧的完备化。
3. 如果$L$的绝对值是平凡的，那么$e$和$f$是什么？
:::
