---
title: 当指数能被 p 整除时
---

@thm:ramk-kummer-dedekind要求在使用前先确定$a$的指数。为了计算该指数，我们需要第 2 章中的搜索方法，对许多候选值逐一检验。戴德金发现，多项式$f(x)$本身只需一次除法就能回答这个问题。本节我们证明他的判别法，并遇到一个域，在这个域中，该判别法对每个生成元都失效。

## 戴德金准则

我们沿用以下记号：$f(x)$是$a \in \mathcal{O}_K$的最小多项式，$K = \mathbb{Q}(a)$，且
$$ f(x) = h_1(x)^{e_1} \cdots h_r(x)^{e_r} + p\,u(x) , $$ {#eq:ramk-criterion-setup}
其中$h_i(x)$是首一且具有整数系数的多项式，其约化形式$\bar h_i(x)$是不可约且互不相同的。

::: theorem thm:ramk-criterion (戴德金准则) {lean="none: Mathlib does not have the criterion of Dedekind in this form, and the proof is a long computation with polynomials over the field with p elements"}
素数$p$整除指数$[\mathcal{O}_K : \mathbb{Z}[a]]$当且仅当存在某个$i$，使得$e_i \geq 2$和$\bar h_i(x)$都在$\mathbb{F}_p[x]$中整除$\bar u(x)$。
:::

所以**戴德金准则**只考察重复因子。如果$\bar f(x)$中没有重复因子，则$p$不能整除指数。该定理还表明，答案与提升$h_i(x)$的选择无关。

::: proof
设$R = \mathbb{Z}[a]$和$P(x) = h_1(x)^{e_1} \cdots h_r(x)^{e_r}$，所以$P(a) = -p\,u(a)$。

*该条件是充分的。* 设$e_1 \geq 2$，且$\bar h_1(x)$整除$\bar u(x)$。令$Q(x) = P(x)/h_1(x)$和$z = Q(a)/p$。多项式$Q(x)$是首一的，次数小于$n$。因此在基$1, a, \dots, a^{n-1}$下，数$z$的坐标是$1/p$，且$z \notin R$。我们来证明$z$是$K$中的整数。设$M = pR + h_1(a)R$。则
$$ z \cdot p = Q(a) \in M , \qquad z \cdot h_1(a) = P(a)/p = -u(a) \in M . $$
第一个成立是因为 $e_1 \geq 2$，所以 $h_1(x)$整除 $Q(x)$。第二个成立是因为 $u(x)$是 $h_1(x)$乘以一个多项式，再加一个关于 $p\mathbb{Z}[x]$的多项式。所以 $zM \subseteq M$。群 $M$是有限生成的，且不是 $0$，并且位于一个域中。因此它是关于 $\mathbb{Z}[z]$的忠实模，且 $z$在 $\mathbb{Z}$上是整的（A7，@thm:intx-integral-criteria）。现在 $z \in \mathcal{O}_K$、$z \notin R$和 $pz \in R$。群 $\mathcal{O}_K/R$有一个阶为 $p$的元素，所以 $p$整除它的阶。

*该条件是必要的。* 假设 $p$ 整除指数，但对于每一个 $i$，要么 $e_i = 1$，要么 $\bar h_i(x)$ 都不整除 $\bar u(x)$。由柯西定理可知存在 $z \in \mathcal{O}_K$，使得 $z \notin R$ 且 $pz \in R$。令 $\mathfrak{c} = \{s \in R : sz \in R\}$。这是 $R$ 的一个理想，包含 $p$ 但不包含 $1$。因此它位于 $R$ 的一个极大理想 $M$ 中，且满足 $p \in M$。如同在 @thm:ramk-kummer-dedekind 证明的第 2 步中对 $R/pR \cong \mathbb{F}_p[x]/(\bar f(x))$ 的应用，我们有 $M = pR + h_i(a)R$，其中 $i$ 为某个元素。我们来证明局部环 $R_M$ 的极大理想是主理想。

- 设 $e_i = 1$，并令 $Q(x) = P(x)/h_i(x)$。则 $\bar h_i(x)$不能整除 $\bar Q(x)$，所以 $Q(a) \notin M$。由 $h_i(a)Q(a) = -p\,u(a)$得 $h_i(a) \in pR_M$。因此 $p$生成极大理想。
- 设 $e_i \geq 2$。则 $\bar h_i(x)$不能整除 $\bar u(x)$，所以 $u(a) \notin M$。由 $p\,u(a) = -P(a)$得 $p \in h_i(a)R_M$。因此 $h_i(a)$生成极大理想。

在两种情况下，都有某个元素生成 $R_M$ 的极大理想。环 $R$ 是诺特环，因此 $R_M$ 是一个诺特局部整环。由 A7，@lem:dede-powers，它的非零理想都是其极大理想的幂。因此它的维数是 $1$，并且它是离散赋值环，也是整闭的（A7，@thm:dede-dvr）。数 $z$ 在 $R_M$ 上是整的，并且位于其分式域 $K$ 中，因此 $z = w/s$ 与 $w \in R$ 和 $s \in R \setminus M$。于是 $sz = w \in R$，故得 $s \in \mathfrak{c} \subseteq M$。这是一个矛盾。
:::

::: example ex:ramk-criterion-pure (三次纯多项式在 3 处的情形)
设 $f(x) = x^3 - m$，其中 $m$无立方因子，$m > 1$。模 $3$时，它是 $(x - m)^3$，因为 $m^3 \equiv m$。这里
$$ x^3 - m = (x - m)^3 + 3u(x) , \qquad u(x) = mx^2 - m^2x + \frac{m^3 - m}{3} , $$
$\bar h_1(x) = x - m$整除$\bar u(x)$当且仅当$u(m) = (m^3 - m)/3$能被$3$整除。因此$3$整除$\sqrt[3]{m}$的指数当且仅当$m^3 \equiv m \pmod 9$，即当$m \equiv 0, 1$或$8 \pmod 9$。对于$m = 2$，其指数与$3$互素。对于$m = 10$，则不然，证明得到了缺失的整数$z = (\theta - 10)^2/3$。它与第 2 章中的整数$(1 + \theta + \theta^2)/3$相差$33 - 7\theta$这一$\mathbb{Z}[\theta]$的元素。
:::

## 没有良好生成元的域

如果$p$整除$a$的指数，我们可以尝试该域的另一个生成元。对于$\sqrt[3]{10}$来说，这很有帮助，因为$\mathcal{O}_K = \mathbb{Z}[b]$与$b = (1 + \theta + \theta^2)/3$（@ex:nfld-power-basis）。戴德金发现了一个域，其中没有任何方法有效[@dedekind1878]。

设$a$是$x^3 - x^2 - 2x - 8$的一个根，$K = \mathbb{Q}(a)$。由@ex:nrmd-dedekind知，一个整数基是$1, a, c$，其中$c = (a^2 + a)/2$，且$d_K = -503$。该准则证实了$a$的指数为偶数：模 $2$时，该多项式为$x^2(x + 1)$，且
$$ x^3 - x^2 - 2x - 8 = x^2(x + 1) + 2(-x^2 - x - 4) , $$
其中$x$整除$x^2 + x$。因此无法用$a$因式分解$2$。我们直接在$\mathcal{O}_K$中计算。

::: proposition prop:ramk-no-power-basis (戴德金的三次域) {lean="none: the cubic field of Dedekind needs explicit computations of its integers and of the splitting of 2, which Mathlib does not have"}
设$K$为上述域。

1. 素数$2$在$K$中完全分裂。
2. 若$b \in \mathcal{O}_K$和$K = \mathbb{Q}(b)$，则$b$的指数为偶数。因此$K$没有幂整数基。
:::

::: proof
1. 由$a^3 = a^2 + 2a + 8$得到这些乘积：
$$ a^2 = 2c - a , \qquad ac = 4 + 2c , \qquad c^2 = 6 + 2a + 3c . $$ {#eq:ramk-dedekind-table}
模 $2$下它们是 $a^2 = a$、$ac = 0$ 和 $c^2 = c$。因此从 $\mathcal{O}_K$ 到 $\mathbb{F}_2$ 的同态由 $a$ 和 $c$ 在 $\mathbb{F}_2$ 中的取值给出，且这两个值的乘积为 $0$。取值 $(a, c)$ 是 $(0, 0)$、$(1, 0)$ 和 $(0, 1)$。这三个同态的核是三个不同的素理想，范数都是 $2$。由于 $[K : \mathbb{Q}] = 3$，@thm:ramk-fundamental 没有余地容纳其他素理想，所有 $e_i$ 和 $f_i$ 都是 $1$。
2. 假设 $b$ 的指数是奇数。根据 @thm:ramk-kummer-dedekind，$b$ 的最小多项式模 $2$ 后有三个不同的次数为 $1$ 的因式。但 $\mathbb{F}_2[x]$ 中只有一个次数为 $1$ 的首一多项式：$x$ 和 $x + 1$ 是仅有的两个：x 和 x+1。
:::

这个论证在@fig:ramk-index中已有，其中没有哪一步是只对$2$才成立的。

::: figure fig:ramk-index {fig=t2-ramk-index width=0.85}
为何指数总是偶数。该域有三个范为$2$的素元，一个奇数指数的整数$b$会将它们映射到$\mathbb{F}_2$中的三个不同的根。仅有两个元素，因此有两个素元将$b$映射到同一个根。
:::

若一个素数$p$在次数为$n > p$的域中完全分裂，则$p$整除每一个满足$K = \mathbb{Q}(b)$的整数$b$的指数。亨塞尔研究了整除所有指数的素数@hensel1894。另一方面，大素数不会造成麻烦。素数$59$、$73$、$79$和$97$在戴德金域中完全分裂，$2$也是如此。对于这些素数，$a$的指数与$p$互素，且$f(x)$有三个不同的根。模$59$，这三个根是$11$、$20$和$29$。小于$59$的奇素数都不在此域中完全分裂。

::: check chk:ramk-criterion
1. 利用该准则证明：$x^3 - x - 1$的根的指数不被任何素数$p \neq 23$整除，然后证明它等于$1$。
2. 对于$f(x) = x^2 - d$，其中$d \equiv 1 \pmod 4$且$p = 2$，求$u(x)$在$h_1(x) = x - 1$下的对应量，并将该判别法与二次域的情形作比较。
3. 在满足 $(2) = \mathfrak{p}\mathfrak{q}$ 的三次域中，若两个素理想的范数分别为 $2$ 和 $4$，素数 $2$ 是否整除其中的每一个指数？
:::
