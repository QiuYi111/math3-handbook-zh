---
title: 练习
---

::: exercise exr:lhen-root-minus-one {level=1}
求$-1$在$\mathbb{Q}_{13}$中两个平方根各自的前四位数字。
:::

::: exercise exr:lhen-cubes-seven {level=1}
$2, 6, 7, 8$中的哪些数是$\mathbb{Q}_7$中的立方数？
:::

::: exercise exr:lhen-factor-three {level=1}
将$x^3 - x + 6$模$3$分解因式，再求出提升后的分解式模$27$的因式（系数在$\mathbb{Z}_3[x]$中）。
:::

::: exercise exr:lhen-no-simple-root {level=1}
求一个系数在$\mathbb{Z}$中的首一不可约多项式$f(x) \in \mathbb{Q}[x]$，它在$\mathbb{Z}_2$中有根，但模$2$没有单根。
:::

::: exercise exr:lhen-artin-schreier {level=2}
设$a \in \mathbb{Z}_2$。证明：$x^2 + x + a$在$\mathbb{Q}_2$中有根，当且仅当$a$是偶数。那么判别式对此又说明了$\mathbb{Z}_2$的单位中哪些是平方？
:::

::: exercise exr:lhen-not-integral {level=2}
设$f(x) = x^n + a_{n - 1}x^{n - 1} + \dots + a_0$在$\mathbb{Q}_p$上不可约，且$a_0 \notin \mathbb{Z}_p$成立。证明$\lvert a_i \rvert < \lvert a_0 \rvert$对$1 \leq i \leq n - 1$成立。这比@cor:lhen-ends更强。给出一个次数为$3$且满足$a_1, a_2 \notin \mathbb{Z}_p$的例子。
:::

::: exercise exr:lhen-quartic-every-prime {level=2}
证明$x^4 + 1$在$\mathbb{Q}$上不可约，并且对每个素数，它模该素数都是两个次数为$2$的多项式之积。利用$-1, 2, -2$中有一个是模$p$的平方这一事实。
:::

::: exercise exr:lhen-hyperbola {level=2}
对一切$n \geq 1$，求$xy - p$模$p^n$的零点个数。对模$p$的哪些零点，@prop:lhen-smooth的计数会失效？
:::

::: exercise exr:lhen-roots-power-series {level=2}
求$\mathbb{F}_q((t))$中所有单位元，即各阶单位根。
:::

::: exercise exr:lhen-accuracy {level=2}
设$K$是一个域，满足$2 \neq 0$，且在它自身的赋值下完备（定义在$K$的绝对值下）。设有$u, a \in \mathcal{O}$，以及满足$f(a) \neq 0$和$t = \lvert f(a) \rvert/\lvert f'(a) \rvert^2 < 1$的$f(x) = x^2 - u$。

1. 证明@prop:lhen-newton的牛顿序列对所有$n$都满足$\lvert \xi - a_n \rvert = \lvert 2a \rvert\,t^{2^n}$。因此那里的界不能再改进。
2. 从$a = 3$出发，经过多少步能得到$\sqrt2 \in \mathbb{Q}_7$，且有$100$个数字正确？
:::

::: exercise exr:lhen-selmer-small {level=2}
证明塞尔默方程$3x^3 + 4y^3 + 5z^3 = 0$在$\mathbb{Q}_2$、$\mathbb{Q}_3$和$\mathbb{Q}_5$中都有不同于$(0, 0, 0)$的零点。寻找满足一个坐标为$0$的零点。
:::

::: exercise exr:lhen-selmer-large {level=3}
证明对每个素数$p > 5$，方程@exr:lhen-selmer-small在$\mathbb{Q}_p$中都有不同于$(0, 0, 0)$的零点。先处理$p \equiv 2 \pmod 3$。对于$p \equiv 1 \pmod 3$，令$C_0$为$\mathbb{F}_p^\times$中立方元构成的群，令$C_1, C_2$为它的另外两个陪集，并计算满足$v + 1 \in C_j$的$v \in C_i$的个数。
:::

::: exercise exr:lhen-factor-digits {level=3}
设$K$是完备的，且$f = gh$和$f^* = g^*h^*$是$\mathcal{O}[x]$中首一多项式的乘积。假设$\bar g = \bar g^*$和$\bar h = \bar h^*$互素。证明
$$ \max(\lVert g - g^* \rVert, \lVert h - h^* \rVert) = \lVert f - f^* \rVert . $$
如果值群是离散的，那么$f$模$\pi^m$的数字决定了两个因子的多少位数字？
:::

::: exercise exr:lhen-liouville {level=3}
设$\xi = \sum_{n \geq 1} p^{n!} \in \mathbb{Z}_p$。证明$\xi$不是任何非零$f(x) \in \mathbb{Z}[x]$的根。比较整数$f(s_N)$的实数大小和$p$-进大小，其中$s_N$是到第$N$项为止的部分和。
:::

::: exercise exr:lhen-algebraic-series {level=3}
设$A$是$\mathbb{Q}[[t]]$中所有在$\mathbb{Q}(t)$上代数的级数组成的环。

1. 证明$A$是一个亨泽尔离散赋值环，剩余域为$\mathbb{Q}$。
2. 证明 $\sqrt{1 + t}$ 包含于 $A$，且 $e(t) = \sum_n t^n/n!$ 不包含。
3. 由此推出$A$不是完备的。再用计数给出第二个证明。
:::

::: exercise exr:lhen-near-polynomials {level=3}
设$f(x) \in \mathbb{Q}_p[x]$是次数为$n$的首一多项式，在代数闭包中无重根。证明存在一个$\varepsilon > 0$，使得每个次数为$n$、满足$\lVert f - g \rVert < \varepsilon$的首一多项式$g(x) \in \mathbb{Q}_p[x]$，在$\mathbb{Q}_p$中与$f(x)$有同样多的根。在根附近用牛顿法，在远离根的地方用紧致性。说明无重根这个条件是必要的。
:::

::: exercise exr:lhen-no-compactness {level=3}
设$\mathcal{O} = \mathbb{Q}[[t]]$，并令$C_m$为所有常数项是整数$n \geq m$的$a \in \mathcal{O}$组成的集合。

1. 证明$C_1 \supseteq C_2 \supseteq \cdots$都是非空闭集，且交为空。在@prop:lhen-compactness的证明中，哪一步对$\mathcal{O}$不成立？
2. 设$f(x) \in \mathcal{O}[x]$是一个非零多项式，只有一个未知量，在代数闭包中无重根。假设对每个$m$，它模$t^m$都有零点。证明它在$\mathcal{O}$中仍有根。
:::

::: exercise exr:lhen-two-absolute-values {level=4 source=schmidt1933}
设$K$是一个域，带有两个非平凡、非阿基米德且不等价的绝对值$\lvert x \rvert_1$和$\lvert x \rvert_2$，它们都是亨泽尔的。证明$K$是分离闭的。取一个次数为$n \geq 2$的不可约可分离多项式$g(x)$，以及由$n$个不同的一次因式$x - c_i$组成的乘积$h(x)$。找一个多项式，它在第一个绝对值下接近$g(x)$，在第二个绝对值下接近$h(x)$。对使$\mathbb{Q}_p$完备的绝对值，能得出什么？
:::

::: exercise exr:lhen-compute-degree-twelve {level=2 compute=true}
在$\mathbb{Z}$上分解因式，求多项式
$$ x^{12} + 2x^{10} + 3x^9 + x^8 + 15x^7 - x^6 + 9x^5 + 20x^4 + 16x^3 + 4x^2 + 5x + 30 . $$
选一个约化后没有重因式的素数。模$p$你找到几个因式？按@lem:lhen-coefficient-bound，你需要多少位数字？你要测试多少个乘积？
:::

::: exercise exr:lhen-lean-simple-root {level=2 lean=true}
在 Lean 中用 Mathlib，设`f : Polynomial ℤ_[p]`和`a : ℤ_[p]`，满足`‖f.eval a‖ < 1`和`‖f.derivative.eval a‖ = 1`。证明存在`z : ℤ_[p]`，满足`f.eval z = 0`和`‖z - a‖ < 1`。使用`hensels_lemma`。
:::

::: lean exr:lhen-lean-simple-root
:::

## 谈谈它

- 用一个例子说明，为什么模$8$的解可能毫无价值，以及在相信它之前要检查什么。
- 牛顿法在$\mathbb{R}$上可能越跑越远。绝对值的哪个性质使得它在$\mathbb{Z}_p$上不会这样？
- 一个朋友说，完备性和亨泽尔引理是一回事。你怎么回答？
- 项目：写一个程序，求多项式模$2, 4, 8, \dots$的解，并画出这些剩余类的树。试试$x^2 - 17$、$x^2 - 5$和@sec:lhen-opening中的三次多项式。你怎样在树中看出根？
