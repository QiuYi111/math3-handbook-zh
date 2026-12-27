---
title: 练习
---

::: exercise exr:tdsc-image-origin {level=1}
在$y^2 = x^3 - x$上，取$e_1 = 0$，$e_2 = 1$，$e_3 = -1$。计算$\delta(0, 0)$，$\delta(1, 0)$和$\delta(-1, 0)$，并检查三组乘积是否等于$(1, 1)$。
:::

::: exercise exr:tdsc-divisors {level=1}
列出 2 和 6 的无平方因子因数，包括正负号。若 $d_1$遍历第一个列表，$d_2$遍历第二个列表，共有多少个候选数？其中有多少个通过测试 $d_1d_2 > 0$？
:::

::: exercise exr:tdsc-real-conic {level=1}
$2x^2 = -y^2 + 1$在$\mathbb{R}$上可解吗？在$\mathbb{Q}$上呢？那么$2x^2 = -y^2 - 1$呢？
:::

::: exercise exr:tdsc-covering-x3-x {level=1}
写出$y^2 = x^3 - x$的覆盖$C_{1,2}$，包含$e_1 = 0$、$e_2 = 1$、$e_3 = -1$。用$v = 0$找到其上的有理点，并求该点在曲线上的像。
:::

::: exercise exr:tdsc-lean-mod8 {level=1 lean=true}
在 Lean 中，用`decide`证明 3 不是模 8 的平方，即证明 `∀ x : ZMod 8, x ^ 2 ≠ 3`。证明：模 8 的每个平方都是 0、1 或 4。同时证明 2 不是模 8 的平方。@sec:tdsc-local和@sec:tdsc-examples的哪些步骤用到了这些事实？
:::

::: exercise exr:tdsc-x3-4x-isogeny {level=2}
@prop:tdsc-n2-n3通过完全的 2-下降求出了$y^2 = x^3 - 4x$的秩。按@sec:tdsc-isogeny中的方法，用 2-同源再求一次。证明$\alpha$的像包含全部四个类$\pm 1$和$\pm 2$，而$y^2 = x^3 + 16x$上的$\bar{\alpha}$的像只包含 1。
:::

::: exercise exr:tdsc-x3-9x-isogeny {level=2}
通过 2-同源求$y^2 = x^3 - 9x$的秩。配对曲线是$y^2 = x^3 + 36x$；用模 2 和模 3 的检验排除它的候选值 2、3 和 6。
:::

::: exercise exr:tdsc-grid-36 {level=2}
取$y^2 = x^3 - 36x$的网格@fig:tdsc-grid。（a）64 个小格中有多少不通过实数检验？（b）找出分别落到$(2, 3)$、$(3, 6)$和$(-2, -2)$上的整点。（c）利用@prop:tdsc-n6的证明，说明$(2, 1)$未被命中。
:::

::: exercise exr:tdsc-x3-5x {level=2}
通过 2-同源求$y^2 = x^3 + 5x$的秩。证明$\alpha$的像为$\{1, 5\}$，在配对曲线$y^2 = x^3 - 20x$上找到一个满足$\bar{\alpha} = -1$的点，并用模 5 的检验排除类 2。
:::

::: exercise exr:tdsc-n7 {level=2}
验证$(25, 120)$在$E_7 : y^2 = x^3 - 49x$上，并计算它在$\delta$下的像。用@thm:tors-nagell-lutz证明它有无限阶。这对数字 7 说明什么？
:::

::: exercise exr:tdsc-congruent-table {level=2 compute=true}
对每一个平方自由数$n \leq 50$，运行@alg:tdsc-rank在$E_n : y^2 = x^3 - n^2x$上，搜索上限为$B = 100$。列出Selmer秩为$s > 0$的$n$，以及满足$f < s$的$n$。提高间隙的上限，并指出哪一个间隙无法被任何界限封闭。
:::

::: exercise exr:tdsc-torsion-index {level=2}
设$E$是$\mathbb{Q}$上秩为$r$的椭圆曲线，$t$是$E(\mathbb{Q})$中满足$2P = O$的点$P$的个数。证明$|E(\mathbb{Q})/2E(\mathbb{Q})| = t \cdot 2^r$。对于@sec:tdsc-isogeny中只有一个 2 阶有理点的曲线，这给出什么结果？
:::

::: exercise exr:tdsc-doubling {level=3}
设$E$是@eq:tdsc-full-two和$P = (x, y)$中的曲线，且$y \neq 0$。证明
$$ x(2P) - e_1 = \frac{\bigl((x - e_1)^2 - (e_1 - e_2)(e_1 - e_3)\bigr)^2}{4y^2} , $$
因此$\delta(2P)$的第一个分量是 1，与@thm:tdsc-descent-hom的预测一致。在$P = (-3, 9)$处检验$y^2 = x^3 - 36x$上的公式。
:::

::: exercise exr:tdsc-rational-roots {level=3}
设$E : y^2 = (x - e_1)(x - e_2)(x - e_3)$，其中$e_i$为互异的有理数，不全为整数。选取一个整数$c > 0$，使得每一个$ce_i$均为整数。证明$(x, y) \mapsto (c^2x, c^3y)$将$E(\mathbb{Q})$映射到一条根为整数的曲线$c^2e_i$上，且不改变$\delta$。推得@thm:tdsc-image-finite与@thm:tdsc-rank-formula对$E$成立。
:::

::: exercise exr:tdsc-odd-classes {level=3}
设$p$为奇素数，$c$为在模$p$下不是平方的整数。（a）利用@prop:tdsc-local-test证明$\mathbb{Q}_p^\times/\mathbb{Q}_p^{\times 2}$恰好由 1、$c$、$p$和$cp$这四个类组成。（b）在$\mathbb{Q}_5$中，10、15、$-1$、$1/5$和 6 哪些是平方？（c）证明$-1$在$\mathbb{Q}_p$中是平方，当且仅当$p \equiv 1 \pmod 4$。
:::

::: exercise exr:tdsc-alpha-first {level=3}
在$E_n : y^2 = x^3 - n^2x$上，点$T_1 = (0, 0)$的作用相当于@sec:tdsc-isogeny中的$T$，其中$a = 0$，$b = -n^2$。证明对于每个点$P$，$\alpha(P)$是$\delta(P)$的第一个分量。由此推出，$\alpha$的像就是$\delta$的像中所有第一分量组成的集合，并对$n = 6$验证这一点。
:::

::: exercise exr:tdsc-selmer-cubic-local {level=4 source=selmer1951}
@prop:tdsc-selmer-cubic中的塞尔默三次曲线$3x^3 + 4y^3 + 5z^3 = 0$在 [@selmer1951] 中研究。找出一个在$\mathbb{R}$上的点，以及$\mathbb{Q}_2$、$\mathbb{Q}_3$和$\mathbb{Q}_5$上的点。对$\mathbb{Q}_2$取$x = y = 1$，对$\mathbb{Q}_5$取$y = 1$和$z = 0$，对$\mathbb{Q}_3$取$x = 0$和$z = 1$，并在 7 附近寻找$y$。
:::

::: exercise exr:tdsc-quartic-model {level=4 source=birch1963}
Birch 和 Swinnerton-Dyer 用机器做下降计算，把覆盖写成四次型$w^2 = g(M, N)$ [@birch1963]。取$y^2 = x^3 - 36x$的覆盖$C_{-3,-1}$，它由方程$v^2 - 3u^2 = 6t^2$和$u^2 + w^2 = 2t^2$给出。（a）用经过第一个二次曲线的点$(u, v, t) = (1, 3, 1)$的直线来参数化它。（b）代入第二个方程，得到四次型$w^2 = g(M, N)$。（c）找出该四次型上的两个有理点，以及它们在曲线上的像。
:::
