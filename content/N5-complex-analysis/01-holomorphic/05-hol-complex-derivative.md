---
title: 复导数
---

N1 把实函数的导数定义为差商的极限（@def:derivative）。同样的定义对复函数也成立，因为我们可以除以复增量。定义看似相同，但极限是当$h \to 0$时在平面上沿所有方向同时取的。因此，复可导是比实可导强得多的条件。

## 定义

::: definition def:hol-complex-differentiable (复导数)
设$U \subseteq \mathbb{C}$为开集，$f \colon U \to \mathbb{C}$且$a \in U$。函数$f$在$a$处**复可导**，当且仅当极限
$$ f'(a) = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h} $$ {#eq:hol-difference-quotient}
存在，其中$h$遍历复数$h \neq 0$且满足$a + h \in U$。数$f'(a)$是$f$在$a$处的**复变导数**。
:::

::: lean def:hol-complex-differentiable
:::

如同N1中一样，这个定义可以表示为不含除法的形式。

::: proposition prop:hol-linear-approximation (用线性近似判断可微性)
函数$f$在$a$处复可微且$f'(a) = c$，当且仅当
$$ f(a + h) = f(a) + c h + r(h) h, \qquad \text{where } r(h) \to 0 \text{ as } h \to 0 , $$ {#eq:hol-linear-approximation}
其中$r(0) = 0$。此时$f$在$a$处连续。
:::

::: proof
由极限存在，取$r(h) = (f(a + h) - f(a))/h - c$对$h \neq 0$成立。反之，@eq:hol-linear-approximation给出$(f(a + h) - f(a))/h = c + r(h) \to c$，于是$f(a + h) - f(a) = (c + r(h)) h \to 0$。
:::

::: lean prop:hol-linear-approximation
:::

所以在$a$附近，函数$f$与映射$z \mapsto f(a) + c(z - a)$很接近。由@sec:hol-polar，当$c \neq 0$时，该映射把辐角旋转$c$，把长度缩放$|c|$倍。复可微要求$f$在$a$附近像是旋转加缩放，这正是复导数强的原因。

## 规则

::: proposition prop:hol-rules (复函数的求导法则)
设$f$和$g$在$a$处复可微。那么$f + g$、$fg$，以及（当$g(a) \neq 0$时）$f/g$，都在$a$处复可微，且
$$ (f + g)' = f' + g', \qquad (fg)' = f'g + fg', \qquad \Big(\frac fg\Big)' = \frac{f'g - fg'}{g^2} . $$
若$f$在$a$处复可微，$g$在$f(a)$处复可微，则$g \circ f$在$a$处复可微，且$(g \circ f)'(a) = g'(f(a)) f'(a)$。
:::

::: proof
N1 对和、积与商（@thm:derivative-rules）以及链式法则（@thm:chain-rule）的证明仅使用了域运算、$f$和$g$在$a$处的连续性，以及极限的规则。这些性质对复数也成立，因此证明可以逐字套用。对于链式法则，形式@eq:hol-linear-approximation避免了除以$f(a + h) - f(a)$，而后者可能为$0$。
:::

::: lean prop:hol-rules
:::

常数函数的导数是$0$，且$z' = 1$。所以由乘积法则和数学归纳法，$(z^n)' = n z^{n - 1}$对$n \ge 1$成立；而每个复系数多项式$p(z) = \sum_{k=0}^{n} c_k z^k$在每一点都复可微，且$p'(z) = \sum_{k=1}^{n} k c_k z^{k - 1}$。有理函数$p/q$在$q \neq 0$的每一点复可微。例如，$(1/z)' = -1/z^2$（$z \neq 0$）。

## 没有复导数的函数

函数$z \mapsto \bar z$和二元实函数一样光滑：它是线性映射$(x, y) \mapsto (x, -y)$。但它没有复导数。

::: proposition prop:hol-conjugate-nowhere (共轭没有复导数)
函数$f(z) = \bar z$在每一点都不可复导。
:::

::: proof
差商是$(\overline{a + h} - \bar a)/h = \bar h / h$。当$h$是实数时，它是$1$；当$h$是纯虚数时，它是$-1$。所以当$h \to 0$时，它没有极限。
:::

::: lean prop:hol-conjugate-nowhere
:::

同样的检验表明，$\operatorname{Re} z$、$\operatorname{Im} z$和$|z|$处处没有复导数：沿实方向和虚方向，差商的极限不同。原因在几何上。@fig:hol-conjugate画出了一个小正方形及它在$z \mapsto \bar z$下的像。像是反射过的正方形，顶点的绕行方向相反。而映射$z \mapsto cz$只旋转和缩放，从不反射。

::: figure fig:hol-conjugate {fig=n5-hol-conjugate width=0.35}
实轴上方的一个正方形，顶点按逆时针顺序为$1$到$4$，以及它在$z \mapsto \bar z$下的像。像的顶点按顺时针排列。两个正方形的有向面积分别是$0.36$和$-0.36$。
:::

::: pitfall
极限@eq:hol-difference-quotient必须沿所有趋近方式存在，而不只是沿直线趋近。函数$f(z) = z^5 / |z|^4$（在$z \neq 0$处且$f(0) = 0$）对实数$t \neq 0$和$|v| = 1$满足$f(tv)/(tv) = v^4/|v|^4$。沿过$v$的直线，极限存在，但依赖于$v$：$v = 1$时为$1$，$v = (1 + i)/\sqrt2$时为$-1$，因为此时$v^2 = i$。所以$f$在$0$处不是复可微的。
:::

::: check chk:hol-complex-derivative
1. 计算$(z^2 + 1)^3$和$z/(z - i)$的复导数。
2. 用定义证明：$f(z) = z \bar z$在$0$处复可微。
3. $\operatorname{Re} z$在哪些点复可微？
:::
