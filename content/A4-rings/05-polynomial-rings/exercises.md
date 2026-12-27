---
title: 练习
---

::: exercise exr:pring-degree-z6 {level=1}
在$(\mathbb{Z}/6)[x]$中运算。

1. 计算 $(2x + 1)(3x + 2)$ 和 $(3x^2 + 1)(2x + 3)$，并比较每个乘积的次数与因式次数之和。
2. 找出两个次数为$1$的多项式$f$和$g$，使得$fg = 0$。
3. @prop:pring-degree的哪一部分失效了，为什么？
:::

::: exercise exr:pring-divide-monic {level=1}
1. 在$\mathbb{Z}[x]$中把$x^5 - 3x^3 + 2x + 7$除以$x^2 + 2x - 1$，再通过乘开验证答案。
2. 在$(\mathbb{Z}/5)[x]$中将$x^4 + 1$除以$x^2 + 2$。余数能说明$x^4 + 1$在$\mathbb{F}_5$上的什么信息？
:::

::: exercise exr:pring-content-compute {level=1}
1. 求$\mathbb{Z}[x]$中$18x^4 - 12x^2 + 30$、$-14x^3 + 21x - 35$和$20x^3 - 30x^2 + 45x$的内容和本原部分，符号约定按@sec:pring-content。
2. 将$\tfrac34 x^2 - \tfrac12 x + \tfrac56$写成$c f_1$，其中$c \in \mathbb{Q}$∈ ℚ，且$f_1$在$\mathbb{Z}[x]$中本原。
:::

::: exercise exr:pring-rational-roots-find {level=1}
使用@alg:pring-rational-roots求出$2x^4 - x^3 - 8x^2 + x + 6$和$3x^3 - x^2 + 3x - 1$的所有有理根。然后将这两个多项式分解为$\mathbb{Z}[x]$中的不可约元素。
:::

::: exercise exr:pring-units-z4 {level=2}
在$(\mathbb{Z}/4)[x]$中工作。

1. 证明 $1 + 2x$ 是一个单位，并求出它的逆元。
2. 证明每个满足$a_0 \in \{1, 3\}$和$a_1, a_2 \in \{0, 2\}$的多项式$a_0 + a_1 x + a_2 x^2$都是单位。这样得到多少个次数至多为$2$的单位？
3. 解释这为什么不与@prop:pring-units矛盾。
:::

::: exercise exr:pring-roots-z15 {level=2}
1. 求$x^2 - 1$在$\mathbb{Z}/15$中的所有根，并将$x^2 - 1$写成两个次数为$1$的首一因式的乘积，写出两种不同的写法。
2. 通过求解$x^2 - 1$模$3$和模$5$的根来解释四个根。
3. @thm:pring-roots的哪一个假设对$\mathbb{Z}/15$不成立？
:::

::: exercise exr:pring-content-product {level=2}
1. 设$f = 4x^2 + 6x + 2$，$g = 9x + 6$。计算$fg$，并验证$\operatorname{cont}(fg) = \operatorname{cont}(f) \operatorname{cont}(g)$。
2. 设$R$是唯一分解整环。证明：若$fg$本原，则$f$和$g$本原。
3. 证明：若$f$本原且$g$首一，则$fg$本原，不用高斯引理。提示：看首项系数，再看$f$中第一个不被给定素数整除的系数。
:::

::: exercise exr:pring-x4-plus-1 {level=2}
证明 $x^4 + 1$ 在 $\mathbb{Z}[x]$ 和 $\mathbb{Q}[x]$ 中不可约。

1. 证明它没有有理根。
2. 利用@prop:pring-irreducible-over-fraction-field，把$\mathbb{Q}$上分解为两个二次多项式的因式分解，化为形如$(x^2 + ax + b)(x^2 + cx + d)$的形式，其中$a, b, c, d$为整数。
3. 比较系数，并证明没有整数满足这些方程。
:::

::: exercise exr:pring-two-x {level=2}
1. 证明$\mathbb{Z}[x]$的理想$(2, x)$是常数项为偶数的多项式构成的集合。
2. 证明$(2, x)$不是主理想。提示：若它有生成元，生成元会整除$2$，所以它是常数。
3. 证明$\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$，因此$(2, x)$是极大理想。
:::

::: exercise exr:pring-evaluation-kernel {level=2}
求每个同态的核，并用首一多项式作除法证明你的答案。

1. $\mathbb{Z}[x] \to \mathbb{Z}$, $f \mapsto f(3)$.
2. $\mathbb{Z}[x] \to \mathbb{Z}[i]$, $f \mapsto f(i)$.
3. $\mathbb{Q}[x] \to \mathbb{R}$, $f \mapsto f(\sqrt 2)$.

这三个像中哪一个是域？
:::

::: exercise exr:pring-gauss-proof {level=3}
不用商环证明@thm:pring-gauss-lemma对$R = \mathbb{Z}$成立。设$f = \sum a_i x^i$和$g = \sum b_j x^j$本原，$p$为素数。设$i$是最小下标，使$p \nmid a_i$，设$j$是最小下标，使$p \nmid b_j$。证明$p$不整除$fg$中$x^{i + j}$的系数。这个证明用了$p$的什么性质？证明@sec:pring-gauss-lemma时又在何处用了同一性质？
:::

::: exercise exr:pring-ufd-proof {level=3}
1. 写出@thm:pring-ufd对$R = \mathbb{Z}$的证明，并指出每处使用了高斯引理的地方。
2. 在$F[x, y] = F[x][y]$中证明$y^2 - x^3$不可约。提示：若$r$是$F(x)$中的根，则它属于$F[x]$，进而$2 \deg r = 3$。
3. 将$x^3 y - x y^3$分解为$\mathbb{Q}[x, y]$中的不可约元素。
:::

::: exercise exr:pring-pid-field {level=3}
设$R$是整环。

1. 证明 $R[x]/(x) \cong R$。
2. 若$R[x]$是主理想整环，则$(x)$是极大理想，因此$R$是域。使用@prop:ufd-pid-irreducible-maximal。
3. 可得$R[x]$是PID当且仅当$R$是域。
4. 设$a \in R$非零且不是单位。求$R[x]$的一个非主理想。
:::

::: exercise exr:pring-nilpotent-units {level=3}
设$R$为一个交换环，且$f = a_0 + a_1 x + \dots + a_n x^n$在$R[x]$中。

1. 证明：若$a$是幂零元，则$1 + a$是$R$的单位。提示：$(1 + a)(1 - a + a^2 - \cdots)$。
2. 若$a_0$是单位，且$a_1, \dots, a_n$是幂零元，则$f$是$R[x]$中的单位。
3. 反过来，设$f$是单位，且$fg = 1$。证明$a_0$是单位。然后对$r$归纳，证明$a_n^{r + 1}$乘以$g$中$x^{m - r}$的系数等于$0$，其中$m = \deg g$。推出$a_n$是幂零元，最后对$n$归纳。
4. 将结果与@exr:pring-units-z4对照。
:::

::: exercise exr:pring-gauss-art42 {level=4 source=gauss1801}
在《算术研究》第42条中，高斯证明了如下结论：若两个首一多项式具有有理系数，且它们的乘积具有整数系数，则这两个多项式都具有整数系数。请阅读该文章的译本。

1. 由@thm:pring-gauss-lemma推导出高斯的结论。
2. 由高斯的结论推出$R = \mathbb{Z}$中的@thm:pring-gauss-lemma。
3. 高斯的证明适用于分母中素数的幂。将其与@exr:pring-gauss-proof的证明进行比较。
:::

::: exercise exr:pring-lagrange {level=4 source=gauss1801}
在《算术研究》第43条中，高斯证明了：模素数$p$的$m$次同余式至多有$m$个根，并把这个定理归功于拉格朗日。

1. 将他的证明与@thm:pring-roots中对$R = \mathbb{F}_p$的证明进行比较。
2. 利用@eq:pring-fermat-product证明威尔逊定理：$(p - 1)! \equiv -1 \pmod p$。
3. 说明该上界在模 $8$ 和模 $15$ 下不成立，并指出证明中的哪一步失效。
:::

::: exercise exr:pring-content-compute-go {level=2 compute=true}
使用`zpoly`包中的@alg:pring-content和@alg:pring-rational-roots。

1. 随机选取1000对次数至多为$6$、系数在$-20$到$20$之间的多项式。对每一对检验$\operatorname{cont}(fg) = \operatorname{cont}(f) \operatorname{cont}(g)$。
2. 对$N = 10$、$100$和$1000$，统计次数为$4$、系数在$-N$到$N$之间的随机多项式有多大比例是本原的。将结果与$0.964$比较，后者接近五个随机整数没有公素因子的概率。
3. 找出$\prod_{k=1}^{8} (kx - (k + 1))$的所有有理根，并记录搜索时间。
:::

## 讨论一下

- 在域上，因式分解中的常数是单位，不计入因式分解。在$\mathbb{Z}$上，它们是因式分解的一部分。与朋友讨论：为什么$\mathbb{Z}[x]$中需要内容，而$\mathbb{Q}[x]$中不需要？
- 高斯引理的证明是模一个素数考察乘积。向朋友解释：为什么只要$(R/(p))[x]$是整环就够了，以及为什么模一个不是素数的数时证明会失效。
- 环$\mathbb{Z}[x]$和$F[x, y]$有唯一分解，但贝祖等式在其中不成立。讨论 F1 的哪些证明在这些环中仍然有效，哪些需要贝祖等式。
- 小型项目：列出模$\mathbb{Z}$、次数为$2$或$3$、系数在$-3$到$3$之间的首一多项式，并按有理根的个数排序。
