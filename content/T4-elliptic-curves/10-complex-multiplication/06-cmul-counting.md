---
title: 计算具有复乘的曲线上的点数
---

第六章计算了$y^2 = x^3 - x$在$\mathbb{F}_p$上的$p \equiv 3 \pmod 4$（@prop:ecff-x3-minus-x）的点数。对于$p \equiv 1 \pmod 4$，它给出了高斯公式$a_p = 2A$并引用了证明（@sec:ecff-supersingular）。本节用$[i]$来证明该公式。

## 弗罗贝尼乌斯与 [i]

设$p$为素数，$E : y^2 = x^3 - x$是定义在$\mathbb{F}_p$上的曲线，其判别式$64 \neq 0$。取满足$i^2 = -1$的$i \in \mathbb{F}_{p^2}$。公式$[i](x, y) = (-x, iy)$定义了$E$在$\overline{\mathbb{F}}_p$上的一个自同态，第9章的论证给出$[i]^2 = [-1]$和$\deg(a + b[i]) = a^2 + b^2$（@sec:isog-endomorphisms）。关系式$[i]^2 = [-1]$由公式直接得出；次数公式由@thm:isog-endomorphism-classification的第1部分取$t = 0$得出。两者在除2以外的任何特征下都成立。设$\varphi(x, y) = (x^p, y^p)$为弗罗贝尼乌斯自同态（@def:ecff-frobenius）。那么
$$ \varphi[i](x, y) = \bigl((-x)^p, \ (iy)^p\bigr) = (-x^p, \ i^p y^p) . $$
由于$i^p = i \cdot (i^2)^{(p - 1)/2} = (-1)^{(p - 1)/2} i$，有两种情况。

- 如果 $p \equiv 1 \pmod 4$，那么 $i^p = i$，所以 $i \in \mathbb{F}_p$和 $\varphi[i] = [i]\varphi$。
- 如果 $p \equiv 3 \pmod 4$，那么 $i^p = -i$，因此 $\varphi[i] = [-i]\varphi = -[i]\varphi$。

在第二种情形下，$\varphi$与$[i]$不可交换，因为$2[i]\varphi \neq 0$。所以由@thm:isog-endomorphism-classification的第 3 部分可知，$E$是超奇异的，正如@prop:ecff-x3-minus-x所发现的。在第一种情形下，下一个定理表明$\varphi$属于$\mathbb{Z}[[i]]$。

::: theorem thm:cmul-gaussian-count (高斯公式)
设$p \equiv 1 \pmod 4$为素数，$E : y^2 = x^3 - x$是$\mathbb{F}_p$上的曲线。存在整数$A$和$B$，使得
$$ p = A^2 + B^2 , \qquad B \text{ even} , \qquad A + B \equiv 1 \pmod 4 . $$
这些条件确定了$A$，以及$B$的符号。此外还有$a_p = 2A$和$\#E(\mathbb{F}_p) = (A - 1)^2 + B^2$。
:::

::: proof
我们先找出八个点。三次式$x^3 - x = x(x - 1)(x + 1)$在$\mathbb{F}_p$上分解，所以$E[2] = \{O, (0, 0), (1, 0), (-1, 0)\}$属于$E(\mathbb{F}_p)$。对于满足$y \neq 0$的点$P = (x, y)$，切线斜率为$\lambda = (3x^2 - 1)/(2y)$，并且
$$ x(2P) = \lambda^2 - 2x = \frac{(3x^2 - 1)^2 - 8x(x^3 - x)}{4y^2} = \frac{(x^2 + 1)^2}{4y^2} . $$
所以$2P = (0, 0)$当且仅当$x^2 = -1$，即$x = \pm i$。对于$x = i$我们得到$y^2 = i^3 - i = -2i = (1 - i)^2$，对于$x = -i$我们得到$y^2 = 2i = (1 + i)^2$。因此四个点$(i, \pm(1 - i))$和$(-i, \pm(1 + i))$具有$2P = (0, 0)$，且它们位于$E(\mathbb{F}_p)$中，因为$i \in \mathbb{F}_p$。由$E[2]$它们构成阶为8的子群$\{P : 2P \in \{O, (0, 0)\}\}$。根据拉格朗日定理，$8$整除$\#E(\mathbb{F}_p)$。

接下来，$E$是普通的。由哈塞界（@thm:ecff-hasse）可知，$|a_p| \le 2\sqrt{p} < p$。所以如果$p \mid a_p$，则$a_p = 0$和$\#E(\mathbb{F}_p) = p + 1 \equiv 2 \pmod 4$，这不被8整除。因此$p \nmid a_p$，且$E$由@def:ecff-supersingular是普通的。

现在我们来证明$\varphi \in \mathbb{Z}[[i]]$。@thm:isog-endomorphism-classification的第3部分（我们引用它来讨论$\mathbb{F}_q$上的曲线）指出，$\operatorname{End}(E)$不是四元数代数中的一个序。它包含$[i]$，所以由第2部分可知，它是虚二次域$K$中的一个序。域$K$包含带有$[i]^2 = -1$的$[i]$，因此$K = \mathbb{Q}([i])$是$\mathbb{Q}(i)$的一个副本。根据@thm:cmul-orders，$K$的每个序都落在$\mathcal{O}_K$中，而由第1部分及$d = 1$可知，该序就是$\mathbb{Z}[[i]]$。因此$\mathbb{Z}[[i]] \subseteq \operatorname{End}(E) \subseteq \mathbb{Z}[[i]]$，并且对于整数$A$和$B$有$\varphi = A + B[i]$。

余下的部分由次数得到。由@prop:ecff-degree(a)，$p = \deg\varphi = A^2 + B^2$。由@prop:ecff-degree(b)，自同态$1 - \varphi$可分，因此其核$E(\mathbb{F}_p)$有$\deg(1 - \varphi)$个点，正如@thm:ecff-hasse的证明中所示。于是
$$ \#E(\mathbb{F}_p) = \deg\bigl((1 - A) - B[i]\bigr) = (1 - A)^2 + B^2 = p + 1 - 2A , $$ {#eq:cmul-gauss-count}
和 $a_p = 2A$。

同余关系来自$8 \mid (1 - A)^2 + B^2$。由于$p$是奇数，$A$和$B$中恰好有一个是奇数。若$B$为奇数且$A$为偶数，则$(1 - A)^2$和$B^2$均为$1 \pmod 8$，其和为$2 \pmod 8$。因此$A$是奇数，$B$是偶数。现在$(1 - A)^2$是$0$或$4 \pmod 8$，取决于$(1 - A)/2$是偶数还是奇数，$B^2$和$B/2$也是如此。当$(1 - A)/2$和$B/2$奇偶性相同时，其和为$0 \pmod 8$。这意味着$4 \mid 1 - A - B$，所以$A + B \equiv 1 \pmod 4$。

最后是唯一性。由@prop:sqs-r2，$r_2(p) = 4(1 + \chi(p)) = 8$。八组数对$(\pm A, \pm B)$和$(\pm B, \pm A)$互不相同，因为$A$是奇数，而$B \neq 0$是偶数。因此它们都是$p$作为两个平方和的所有表示。条件“$B$为偶数”选取了四组数对$(\pm A, \pm B)$。将$A$替换为$-A$会使$A + B$改变$2A \equiv 2 \pmod 4$，因此最后一个条件确定了$A$的符号。将$B$替换为$-B$会使$A + B$改变$2B \equiv 0 \pmod 4$，因此$B$的两个符号都保留。
:::

$B$的两个符号对应$i$的两个选择，因为将$i$替换为$-i$会使得$[i]$变为$-[i]$。

对于不超过50的质数，该定理给出以下数值，而@fig:cmul-gaussian将其绘制到200。每一行都与点的数量统计相符。

| $p$ | $(A, B)$ | $a_p = 2A$ | $\#E(\mathbb{F}_p)$ |
|---|---|---|---|
| 5 | $(-1, 2)$ | $-2$ | 8 |
| 13 | $(3, 2)$ | 6 | 8 |
| 17 | $(1, 4)$ | 2 | 16 |
| 29 | $(-5, 2)$ | $-10$ | 40 |
| 37 | $(-1, 6)$ | $-2$ | 40 |
| 41 | $(5, 4)$ | 10 | 32 |

手算$p = 13$。由于$13 = 3^2 + 2^2$，具有$B$的偶数的候选者是$(\pm 3, \pm 2)$。和$A + B$是$5$或$1$对于$A = 3$，且是$-1$或$-5$对于$A = -3$。因此$A = 3$、$a_{13} = 6$和$\#E(\mathbb{F}_{13}) = 2^2 + 2^2 = 8$。这里$E(\mathbb{F}_{13})$正是证明中找到的阶为8的子群。

::: figure fig:cmul-gaussian {fig=t4-cmul-gaussian width=0.8}
将$\varphi = A \pm B[i]$视为高斯整数$A \pm Bi$，画出$y^2 = x^3 - x$在$\mathbb{F}_p$上的弗罗贝尼乌斯自同态，其中$p \equiv 1 \pmod 4$是200以内的21个素数。42个实心点位于半径为$\sqrt{p}$的圆上，图中画出了$p = 5$、$13$和$197$的圆。灰色小点标出该窗口内$1 + (2 + 2i)\mathbb{Z}[i]$中的点，每个实心点都是其中之一。
:::

具有$A$奇数、$B$偶数以及$A + B \equiv 1 \pmod 4$的点是$1 + (2 + 2i)\mathbb{Z}[i]$，因为$1 + (2 + 2i)(u + vi) = (1 + 2u - 2v) + (2u + 2v)i$，反之，每一个这样的$A + Bi$都来源于整数$u = (A + B - 1)/4$和$v = (B - A + 1)/4$。因此该定理说明了$\varphi \equiv 1$模$2 + 2i$，其范数为8。@exr:cmul-gaussian-factor通过同态$2 + 2[i]$以另一种方式推导出这一点。

## 曲线 y^2 = x^3 + 1

同样的方法适用于@eq:cmul-omega的$E : y^2 = x^3 + 1$和$[\omega]$。这里对素数$p \ge 5$，$\omega$是$x^2 + x + 1$在$\overline{\mathbb{F}}_p$中的一个根。关系式@eq:cmul-omega-relation和次数公式@eq:cmul-omega-degree在$\mathbb{F}_p$上成立，证明相同。由于$\omega^p$也是$x^2 + x + 1$的根，于是有$\varphi[\omega] = [\omega^p]\varphi$。当$p \equiv 2 \pmod 3$时，群$\mathbb{F}_p^\times$中没有 3 阶元素，所以$\omega^p = \omega^2$。于是$\varphi$和$[\omega]$不交换，且$E$是超奇异的，正如@prop:ecff-x3-plus-1所证。当$p \equiv 1 \pmod 3$时，我们有$\omega \in \mathbb{F}_p$和$\varphi[\omega] = [\omega]\varphi$。

::: proposition prop:cmul-eisenstein-count (计算 y^2 = x^3 + 1 上的点数)
设$p \equiv 1 \pmod 3$为素数，$E : y^2 = x^3 + 1$是$\mathbb{F}_p$上的曲线。存在整数$a$和$b$，使得
$$ p = a^2 - ab + b^2 , \qquad a \text{ odd} , \qquad b \text{ even} , \qquad a + b \equiv 1 \pmod 3 . $$
对每一对这样的（数），都有$a_p = 2a - b$和$\#E(\mathbb{F}_p) = (1 - a)^2 + (1 - a)b + b^2$。
:::

::: proof
这里 $p \ge 7$，所以 2 和 3 是 $\mathbb{F}_p$的单位。我们先找出 12 个点。方程 $x^3 + 1$的根 $-1$、$-\omega$、$-\omega^2$位于 $\mathbb{F}_p$中，因此 $E[2] \subseteq E(\mathbb{F}_p)$。对于 $P = (x, y)$，当满足 $y \neq 0$时，切线斜率为 $\lambda = 3x^2/(2y)$，且
$$ x(2P) = \lambda^2 - 2x = \frac{9x^4 - 8x(x^3 + 1)}{4y^2} = \frac{x(x^3 - 8)}{4y^2} . $$
所以 $2P \in \{(0, 1), (0, -1)\}$ 当且仅当 $x = 0$ 或 $x^3 = 8$。这给出了两个点 $(0, \pm 1)$ 和六个点 $(2\omega^k, \pm 3)$，属于 $k = 0, 1, 2$，因为 $8 + 1 = 9$。例如，$\lambda = 2$ 在 $(2, 3)$ 处，因此 $2(2, 3) = (0, 2 \cdot 2 - 3) = (0, 1)$。根据第10.1节，$\{O, (0, 1), (0, -1)\}$ 是 $1 - [\omega]$ 的核，是一个阶为3的子群。具有 $2P$ 的12个点构成 $E(\mathbb{F}_p)$ 的一个子群，因此 $12$ 整除 $\#E(\mathbb{F}_p)$。

若$p \mid a_p$，则由哈塞界得$a_p = 0$，且$\#E(\mathbb{F}_p) = p + 1 \equiv 2 \pmod 3$，不是 12 的倍数。所以$E$是普通的。如同@thm:cmul-gaussian-count的证明，$\operatorname{End}(E)$是$K = \mathbb{Q}([\omega])$中的一个整环，同构于$\mathbb{Q}(\sqrt{-3})$。由@thm:cmul-orders的第一部分取$d = 3$，得$\mathcal{O}_K = \mathbb{Z}[(1 + \sqrt{-3})/2] = \mathbb{Z}[\omega]$，因为$(1 + \sqrt{-3})/2 = 1 + \omega$。故$\varphi = a + b[\omega]$，其中$a$和$b$为整数。由@eq:cmul-omega-degree得$p = \deg\varphi = a^2 - ab + b^2$，且
$$ \#E(\mathbb{F}_p) = \deg\bigl((1 - a) - b[\omega]\bigr) = (1 - a)^2 + (1 - a)b + b^2 = p + 1 - (2a - b) . $$
所以对这一对，$a_p = 2a - b$。

记$N(x, y) = x^2 - xy + y^2$。若$x$或$y$为奇数，则$N(x, y)$为奇数，奇偶、偶奇、奇奇三种情形都是如此。由于$4$整除$N(1 - a, -b) = \#E(\mathbb{F}_p)$，$1 - a$和$b$都是偶数。还有$N(x, y) = (x + y)^2 - 3xy \equiv (x + y)^2 \pmod 3$。由于$3$整除$N(1 - a, -b)$，得到$3 \mid 1 - a - b$。所以数对$(a, b)$具有这三个性质。

最后，设$(a', b')$为任意满足性质的一对，将$\pi = a + b\omega$和$\alpha = a' + b'\omega$代入$\mathbb{Z}[\omega]$。两者范数均为$p$。环$\mathbb{Z}[\omega]$是唯一分解整环，2 和$1 - \omega$是其中的素元（@exr:ufd-eisenstein-integers）。范数为素数的元素是不可约元，由@exr:ufd-norm-prime的论证可知。因此$\alpha$整除$p = \pi\bar{\pi}$，且$\alpha = u\pi$或$\alpha = u\bar{\pi}$，其中$u$为单位。对$(a', b')$的条件说明，$\alpha - 1$被2和$1 - \omega$整除，因为$\omega \equiv 1 \pmod{1 - \omega}$和$(1 - \omega) \cap \mathbb{Z} = 3\mathbb{Z}$。同样的结论也适用于$\pi$和$\bar{\pi} = (a - b) - b\omega$。

假设$\alpha = u\pi$。则$\alpha - \pi = (u - 1)\pi$能被 2 和$1 - \omega$整除。这两个素元都不整除$\pi$，因为其范数$p$与 6 互素。所以两者都整除$u - 1$，且$12 \mid N(u - 1)$。对五个单位$u \neq 1$，$u - 1$的范数分别是 4、3、1、3、1。因此$u = 1$和$\alpha = \pi$。同理，$\alpha = u\bar{\pi}$迫使$\alpha = \bar{\pi}$，其中$2(a - b) - (-b) = 2a - b$。所以每一对都给出相同的$a_p$。
:::

对于$p = 7$，数对$(a, b) = (-1, 2)$具有$1 + 2 + 4 = 7$，其中$a$为奇数，$b$为偶数，且$a + b = 1$。该命题给出$a_7 = -4$和$\#E(\mathbb{F}_7) = 4 + 4 + 4 = 12$。另一组数对是$(-3, -2)$，来自$\bar{\pi}$。对于$p = 13$，数对$(3, 4)$给出$a_{13} = 2$和12个点。

## 一般模式

对这两条曲线，设$K$为复乘域。在使$p = \pi\bar{\pi}$在$K$中分裂的素数处，约化曲线是普通的，弗罗贝尼乌斯的范数为$p$；在其他素数处则是超奇异的。德林证明了这一点：对任何由$\mathcal{O}_K$中元素复乘的曲线，在每个好约化素数处都成立（编号见@deuring1941）。我们引用@cox2013第 14 节中的结论。

在分裂情形下，写出$\pi = (t + s\sqrt{D})/2$与$D = d_K$。然后得到$\operatorname{Tr}\pi = t$和$4p = t^2 + |D|s^2$，这是第10.5节中阿特金与莫雷恩的方程。对于$y^2 = x^3 - x$，我们有$D = -4$、$t = 2A$和$s = B$。一般情况下，理论未确定$t$的符号。对于我们的两条曲线，二阶和三阶的点决定了该符号。

::: check chk:cmul-counting
1. 对$\mathbb{F}_{53}$上的$y^2 = x^3 - x$，利用$53 = 7^2 + 2^2$，求$A$和$a_{53}$。
2. 为什么对每一个$p \equiv 1 \pmod 4$，@thm:cmul-gaussian-count都会得到$\#E(\mathbb{F}_p) \ge 8$？
3. 求$\mathbb{F}_{19}$上$y^2 = x^3 + 1$的满足$b > 0$的数对$(a, b)$，以及点数。
:::
