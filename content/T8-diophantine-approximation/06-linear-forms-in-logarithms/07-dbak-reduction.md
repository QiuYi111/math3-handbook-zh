---
title: 从 10¹⁵ 到一个小型表格
---

斐波那契数$F_{10} = 55$的各位数字相等。是否存在更大的具有这一性质的数？马特维耶夫定理会将范围缩小到$n < 10^{15}$。直接搜索已无法完成，但通过一个连分数计算，可将其缩小至$n \leq 82$。

$\lVert x\rVert$表示从$x$到最近整数的距离。

::: lemma lem:dbak-reduction (约化) {lean="none: not in the pinned Mathlib"}
设$\tau$、$\nu$、$A$、$B$、$M$为实数，且满足$A > 0$、$B > 1$和$M \geq 1$。设$q \geq 1$为整数，且
$$ \varepsilon = \lVert\nu q\rVert - M\lVert\tau q\rVert > 0 . $$ {#eq:dbak-epsilon}
然后不存在整数$m$和$n$使得
$$ \lvert n\tau - m + \nu\rvert < AB^{-n} \qquad\text{and}\qquad \max\Bigl(0, \frac{\log(Aq/\varepsilon)}{\log B}\Bigr) \leq n \leq M . $$ {#eq:dbak-reduction}
:::

::: proof
设 $0 \leq n \leq M$，且假设 $\lvert n\tau - m + \nu\rvert < AB^{-n}$。设 $p$为一个整数，满足 $\lvert\tau q - p\rvert = \lVert\tau q\rVert$。则
$$ q(n\tau - m + \nu) = n(\tau q - p) + \nu q + (np - mq) . $$
最后一个括号是整数，所以 $\lvert\nu q + np - mq\rvert \geq \lVert\nu q\rVert$。因此
$$ qAB^{-n} > \lVert\nu q\rVert - n\lVert\tau q\rVert \geq \lVert\nu q\rVert - M\lVert\tau q\rVert = \varepsilon . $$
所以 $B^n < Aq/\varepsilon$，且 $n < \log(Aq/\varepsilon)/\log B$。
:::

这一步是**Baker-Davenport约化**。Baker与Davenport于1969年发现了它[@bakerdavenport1969]，带有$\varepsilon$的形式归功于Dujella与Pethő[@dujellapetho1998]。我们如何找到$q$？取$\tau$的一个收敛项的分母$q > 6M$。则 $\lVert\tau q\rVert < \frac1q$（@thm:cfr-error），所以 $M\lVert\tau q\rVert < \frac16$。若 $\lVert\nu q\rVert \geq \frac16$，则可应用引理。若 $\varepsilon \leq 0$，则尝试下一个收敛项。$n$的新上界约为 $\log M/\log B$：每做一步就取上界的对数。图@fig:dbak-reduction中有一个小例子。

::: figure fig:dbak-reduction {fig=t8-dbak-reduction width=0.85}
@ex:dbak-fibonacci中的那些数的引理，但把$c = 3$换成$M = 100$和$q = 445$。这些点是$q(n\tau + \nu)$到最近整数的距离。它们位于以水平线$\lVert\nu q\rVert$为中心、半宽为$M\lVert\tau q\rVert$的条带内。一个解需要一个位于曲线$qAB^{-n}$下方的点。从$n = 19$开始，曲线就位于条带下方。
:::

这个引理在$\nu = a + b\tau$用小整数$a, b$（@exr:dbak-reduction-fails）时永不适用。对于$\nu = 0$，$\tau$的连分数部分商给出了答案。本节的程序处理端点为精确整数的区间，因此每个不等式都得到了证明。

## 具有相同数字的斐波那契数

::: example ex:dbak-fibonacci (55 是最大的)
由@thm:dbak-matveev（已陈述）及@lem:dbak-reduction可知，唯一具有相同十进制数字的斐波那契数是$0, 1, 2, 3, 5, 8$和$55$。我们使用@fig:dbak-pipeline的四个步骤。

*线性形式。* 设 $F_n = c\,\frac{10^m - 1}9$，其中数字为$1 \leq c \leq 9$，且 $n \geq 13$。我们有 $\sqrt5F_n = \varphi^n - \psi^n$，其中 $\psi = -1/\varphi$。令
$$ \Gamma = \varphi^n10^{-m}\frac{9}{c\sqrt5} - 1 = 10^{-m}\Bigl(\frac{9\psi^n}{c\sqrt5} - 1\Bigr) . $$ {#eq:dbak-fibonacci}
如同$\frac9{\sqrt5}\varphi^{-13} < 0.01$，括号为负，所以$\Gamma \neq 0$和$\lvert\Gamma\rvert < 1.01 \cdot 10^{-m}$。由$F_n < 10^m$得$\varphi^n < \sqrt5 \cdot 10^m + 1$，因而$\lvert\Gamma\rvert < 2.3\,\varphi^{-n}$。

*第一个上界。* 取 $K = \mathbb{Q}(\sqrt5)$，$d = 2$，以及数$\varphi$、$10$和$\frac9{c\sqrt5}$，其指数分别为$n$、$-m$和$1$。由于 $10^{m-1} \leq F_n < \varphi^n$，我们有 $m \leq n$，且 $B = n$ 是允许的。前两个高度给出 $A_1 = \log\varphi$ 和 $A_2 = 2\log10$。第三个数的平方是 $\frac{81}{5c^2}$，所以由@eq:dbak-height-rational，对于最简分数$\frac uw$，$2h$ 是 $\log\max(u, w)$。最大值是 $\log320$，在 $c = 8$ 时取到。由@prop:dbak-height-rules的第 3 部分，$\lvert\log\alpha\rvert \leq d\,h(\alpha)$，所以 $A_3 = \log320$ 是允许的。由@thm:dbak-matveev得
$$ n\log\varphi - \log2.3 < -\log\lvert\Gamma\rvert < 1.24 \cdot 10^{13}(1 + \log n) . $$
这对 $n \geq 10^{15}$ 不成立。所以 $n < 10^{15}$。

*约化。* 设 $\tau = \frac{\log\varphi}{\log10} = 0.208987\ldots$ 和 $\nu = \log\frac9{c\sqrt5}/\log10$。由于 $\lvert\Gamma\rvert < 0.005$，数 $\Lambda = \log(1 + \Gamma)$ 有 $\lvert\Lambda\rvert < 2.4\,\varphi^{-n}$，除以 $\log10$ 后
$$ \lvert n\tau - m + \nu\rvert < 2\varphi^{-n} . $$
我们使用@lem:dbak-reduction与$M = 10^{15}$、$A = 2$和$B = \varphi$。$\tau = [0; 4, 1, 3, 1, 1, 1, 6, 4, 2, \dots]$的第一个收敛项，其分母大于$6M$，具有$q = 9146274886090674$。对于九个数字$\varepsilon$位于$0.120$（$c = 7$）和$0.485$之间。因此，在所有九种情况下都有$n \leq 82$。

*表。* 程序计算 $F_{13}, \dots, F_{82}$。其中没有各位数字相同的数。在 $F_0, \dots, F_{12}$ 中有 $0, 1, 1, 2, 3, 5, 8$ 和 $55$。
:::

::: figure fig:dbak-pipeline {fig=t8-dbak-pipeline width=0.95}
斐波那契数列的四个步骤。仅第一步使用了本书中未证明而直接陈述的定理。
:::

Luca 于 2000 年用初等方法，借助同余关系证明了这一点 [@luca2000]。用对数的方法更一般，@exr:dbak-alternating 再次用到了它。

## Baker 与 Davenport 的方程

::: example ex:dbak-davenport (两个方程有一个共同的未知数)
由@thm:dbak-matveev（已述）及@lem:dbak-reduction可知，$3x^2 - 2 = y^2$与$8x^2 - 7 = z^2$有整数解$y$和$z$的唯一正整数$x$为$x = 1$和$x = 11$。

*两个序列。* 设 $x, y, z > 0$。则 $w = y + x\sqrt3$ 满足 $w(y - x\sqrt3) = -2$。把 $w$ 乘以 $2 + \sqrt3$ 的幂次，该幂次的范数为 $1$，直到它落入 $(\sqrt3 - 1, \sqrt3 + 1]$。两端之商为 $2 + \sqrt3$，所以这是可以做到的。新的 $x$ 是 $\frac{1}{2\sqrt3}(w + \frac2w)$。这个关于 $w$ 的凸函数在两个端点处都为 $1$，且为正，所以 $x = 1$，且 $w = \sqrt3 + 1$。因此原来的 $w$ 是 $(1 + \sqrt3)(2 + \sqrt3)^m$，且 $m \geq 0$，因为 $w \geq 1 + \sqrt3$。同样，$z + x\sqrt8$ 可以通过乘以 $3 + \sqrt8$ 的幂次移到 $[\sqrt8 - 1, 5 + 2\sqrt8)$。在那里 $x < 2$，所以 $z + x\sqrt8 = (\pm1 + \sqrt8)(3 + \sqrt8)^k$，其中 $k \geq 0$。

*线性形式。* 设 $P = \frac1{\sqrt3}(y + x\sqrt3)$ 和 $Q = \frac1{\sqrt8}(z + x\sqrt8)$。两个方程都给出 $2x$，即
$$ P + \frac{2}{3P} = 2x = Q + \frac{7}{8Q} . $$ {#eq:dbak-two-sequences}
函数 $t + \frac2{3t}$ 在 $t \geq 1$ 时递增，且 $P > 1$。若 $P \leq Q$，则左边至多为 $Q + \frac2{3Q}$，这太小了。所以 $P > Q$ 且 $P - Q < \frac7{8Q}$。令 $m \geq 1$。则 $x \geq 3$，从而 $Q > 0.96P$ 成立。对于 $\Lambda = \log\frac PQ$ 我们得到
$$ 0 < \Lambda < \frac PQ - 1 < \frac{7}{8Q^2} < 0.385\,(2 + \sqrt3)^{-2m} . $$
这里$\Lambda = m\log(2 + \sqrt3) - k\log(3 + \sqrt8) + \log\alpha_3$与$\alpha_3 = \frac{(1 + \sqrt3)\sqrt8}{\sqrt3(\sqrt8 \pm 1)}$，且$k \leq m$因为$Q < P$。

*第一个上界。* 所有数都在 $\mathbb{Q}(\sqrt2, \sqrt3)$ 中，所以 $d = 4$。两个单位的高度给出 $A_1 = 2\log(2 + \sqrt3)$ 和 $A_2 = 2\log(3 + \sqrt8)$。数$1 + \frac1{\sqrt3}$和$1 \pm \frac1{\sqrt8}$分别有多项式$3x^2 - 6x + 2$和$8x^2 - 16x + 7$，其 Mahler 测度为 $3 + \sqrt3$ 和 $8 + \sqrt8$，所以 $A_3 = 2\log(3 + \sqrt3) + 2\log(8 + \sqrt8)$ 是允许的。对 $\Gamma = \frac PQ - 1$，@thm:dbak-matveev 给出 $2m\log(2 + \sqrt3) < 4 \cdot 10^{14}(1 + \log m)$，因而 $m < 10^{16}$。

*约化。* 除以 $\log(3 + \sqrt8)$，并取 $A = 0.22$ 和 $B = (2 + \sqrt3)^2$。取 $q = 94729525691142289$ 时，引理对符号 $+$ 给出 $m \leq 14$，对符号 $-$ 给出 $m \leq 15$。再以这些界作为 $M$，并取 $q = 87$ 和 $q = 518$ 做第二步，得到 $m \leq 1$ 和 $m \leq 2$。

*表.* 对于$m = 0, 1, 2$我们有$x = 1, 3, 11$，而$8x^2 - 7$是$1$，$65$和$961 = 31^2$。
:::

数 $1, 3, 8, 120$ 中任意两个数与 $1$ 的乘积都是平方数。若 $N > 0$ 能代替 $120$，则 $N + 1 = x^2$，且 $3x^2 - 2$ 和 $8x^2 - 7$ 都是平方数。所以 $x = 11$ 且 $N = 120$ [@bakerdavenport1969]。

::: check chk:dbak-reduction
1. 设 $\varepsilon = 0.1$，$q = 1000$，$A = 2$ 和 $B = 10$。还剩下哪些 $n \leq M$？
2. 为什么 $M\lVert\tau q\rVert$ 必须很小？收敛项的哪个性质保证了这一点？
3. 在@ex:dbak-fibonacci中，哪里用到了$n \geq 13$？
:::
