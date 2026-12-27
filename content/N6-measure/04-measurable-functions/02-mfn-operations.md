---
title: 运算与极限
---

第一章的黎曼积分在取点态极限时出了问题。函数$x^n$在$[0, 1]$上连续，但其极限在$[0, 1)$上为$0$，在点$1$处为$1$，因此不连续。可测函数没有这个问题。本节说明，所有通常的运算和所有点态极限都保持函数的可测性。

## 扩展实数轴

实数的上确界可以是$\infty$。例如$\sup_n n x$在每个$x > 0$处都是$\infty$。所以我们允许取值为$\pm\infty$。

::: definition def:mfn-extended-reals (扩展实数轴)
**扩展实数轴**是$\overline{\mathbb{R}} = [-\infty, \infty] = \mathbb{R} \cup \{-\infty, \infty\}$，其序为对每个实数$x$有$-\infty < x < \infty$。集合$B \subseteq \overline{\mathbb{R}}$是博雷尔集，当且仅当$B \cap \mathbb{R}$是$\mathbb{R}$中的博雷尔集。可测空间上的函数$f : X \to \overline{\mathbb{R}}$可测，当且仅当对每个这样的$B$有$f^{-1}(B)$可测。
:::

$\overline{\mathbb{R}}$的每个子集在$\overline{\mathbb{R}}$中都有上确界和下确界，因此我们采用它。在算术中，规定对$x > -\infty$有$x + \infty = \infty$，对$x > 0$有$x \cdot \infty = \infty$。我们还规定$0 \cdot \infty = 0$。最后这条规则对积分是合适的：一个函数若在零测集上取$\infty$，或在无穷测度集上取$0$，就贡献$0$。和$\infty + (-\infty)$没有值。

@prop:mfn-test-sets中的判别准则对$f : X \to \overline{\mathbb{R}}$成立：$f$可测，当且仅当对每个实数$t$，$\{f > t\}$可测。事实上，点$\pm\infty$来自集合$\{f = \infty\} = \bigcap_n \{f > n\}$和$\{f = -\infty\} = \bigcap_n \{f > -n\}^c$。

## 和、积、最大值

先看主技巧的一个具体例子。在$\mathbb{R}$上取$f(x) = x$和$g(x) = 1 - x$，使得$f + g = 1$成立。取高度$t = 0.5$。若点$x$满足$f(x) + g(x) > 0.5$，在$0.5 - g(x)$和$f(x)$之间取一个有理数$q$；由$f(x) > 0.5 - g(x)$可知这是可行的。于是$x$属于$\{f > q\} \cap \{g > 0.5 - q\}$。因此集合$\{f + g > t\}$是可数个交集的并，而每个交集由我们已知可测的集合构成。

::: theorem thm:mfn-operations (可测函数的运算)
设$f, g : X \to \mathbb{R}$可测且$c \in \mathbb{R}$。则$f + g$、$c f$、$f g$、$\max(f, g)$、$\min(f, g)$和$|f|$均可测；当$g$没有零点时，$f / g$也可测。
:::

::: proof
对于和，上述具体例子的论证给出：对每个实数$t$，
$$ \{f + g > t\} = \bigcup_{q \in \mathbb{Q}} \big(\{f > q\} \cap \{g > t - q\}\big) . $$
若$x$属于右边，则$f(x) + g(x) > q + t - q = t$。反之，若$f(x) + g(x) > t$，取有理数$q$满足$t - g(x) < q < f(x)$，则$x$属于右边。右边是可数个可测集的并。

对于连续的$g$，函数$c f$、$|f|$和$f^2$都是$g \circ f$的复合，因此由@prop:mfn-composition可知它们可测。于是$f g = \frac14 \big((f + g)^2 - (f - g)^2\big)$可测。对于最大值，$\{\max(f, g) > t\} = \{f > t\} \cup \{g > t\}$，且$\min(f, g) = -\max(-f, -g)$。最后，$1/g$是$g$与$\mathbb{R} \setminus \{0\}$上的连续映射$y \mapsto 1/y$的复合，所以$f/g = f \cdot (1/g)$可测。
:::

特别地，正部$f^+ = \max(f, 0)$和负部$f^- = \max(-f, 0)$都是可测的，且$f = f^+ - f^-$、$|f| = f^+ + f^-$。第五章通过这两个部分定义$f$的积分。

## 极限

现在取函数序列$f_1, f_2, \dots$，其中各函数为$X \to \overline{\mathbb{R}}$。它们的上确界、下确界、上极限和下极限都在每一点处取。例如$(\limsup_n f_n)(x) = \limsup_n f_n(x)$，如@def:limsup所定义。

::: theorem thm:mfn-limits (可测函数的极限)
设$f_1, f_2, \dots : X \to \overline{\mathbb{R}}$可测。则$\sup_n f_n$、$\inf_n f_n$、$\limsup_n f_n$和$\liminf_n f_n$均可测。若对每个$x$有$f_n(x) \to f(x)$，则$f$可测。
:::

::: proof
上确界在$x$处高于$t$，当且仅当某个$f_n(x)$高于$t$，所以
$$ \Big\{\sup_n f_n > t\Big\} = \bigcup_n \{f_n > t\} , $$
这是可数个可测集的并。于是$\inf_n f_n = -\sup_n (-f_n)$可测。接着$\limsup_n f_n = \inf_n g_n$，其中$g_n = \sup_{k \ge n} f_k$，而每个$g_n$由第一步可知可测。同样地，$\liminf_n f_n = \sup_n \inf_{k \ge n} f_k$可测。若每一点都有$f_n \to f$，则$f = \limsup_n f_n$。
:::

@fig:mfn-envelopes展示了两个函数$\limsup f_n$和$\liminf f_n$，它们对应一个不收敛的序列。

::: figure fig:mfn-envelopes {fig=n6-mfn-envelopes width=0.8}
函数$f_n(x) = (-1)^n (1 + 1/n) \sin(\pi x)$在$[0, 1]$上画出，取$n = 1, \dots, 6$，用细线表示。偶数项递减到$\sin(\pi x)$，即上极限；奇数项递增到$-\sin(\pi x)$，即下极限。该序列只在$0$和$1$处收敛。
:::

因此，可测函数类在点态极限下封闭。$x^n$在$[0, 1]$上的极限是$\{1\}$的指示函数，它是博雷尔可测函数。连续函数序列的极限可能复杂得多，但仍然可测。序列收敛的点集也可测（@exr:mfn-convergence-set）。

该定理用到了序列的可数性。对不可数多个可测函数取上确界，结果未必可测：取一个非博雷尔集$E \subseteq \mathbb{R}$，就有$\mathbf{1}_E = \sup_{a \in E} \mathbf{1}_{\{a\}}$。

::: check chk:mfn-operations
1. 设$f_n(x) = n x$定义在$\mathbb{R}$上。把$\sup_n f_n$和$\inf_n f_n$作为映入$\overline{\mathbb{R}}$的函数求出。
2. 证明$f^+ = \frac12 (|f| + f)$，并给出$f^+$可测的另一种证明。
3. 设$f$是可测的。函数$x \mapsto \lfloor f(x) \rfloor$是可测的吗？
:::
