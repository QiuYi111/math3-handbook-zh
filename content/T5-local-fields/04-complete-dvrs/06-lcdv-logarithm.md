---
title: 对数与指数
---

本节中$K$的特征为$0$，$k$的特征为$p > 0$。我们用$v$表示$v_K$，用$e$表示$e_K$。对数级数和指数级数都有分母，我们先估计它们的速度。

::: lemma lem:lcdv-denominators ($n$与$n!$的赋值) {lean="none: this library has only the valuation of the factorials, not the bounds for the terms"}
对于每个整数 $n \geq 1$，
$$ v(n) \leq \frac{e(n - 1)}{p - 1} , \qquad v(n!) = \frac{e(n - s_p(n))}{p - 1} \leq \frac{e(n - 1)}{p - 1} , \qquad v(n) \leq e\log_p n . $$ {#eq:lcdv-denominators}
这里$s_p(n) \geq 1$是$n$在$p$进制下的各位数字之和，而$\log_p$是以$p$为底的实对数。
:::

::: proof
$n!$的公式是 Legendre 公式乘上$e = v(p)$，后者见@thm:cheb-legendre-formula。由于$n$整除$n!$，第一个结论成立。若$p^a$整除$n$，则$p^a \leq n$和$a \leq \log_p n$。
:::

对于$x \in \mathfrak{m}_K$，我们有$v(x^n/n) \geq n - e\log_p n \to \infty$。所以级数
$$ \log u = \sum_{n \geq 1} \frac{(-1)^{n + 1}}n (u - 1)^n , \qquad u \in U_K^{(1)} , $$ {#eq:lcdv-log}
收敛。这个函数$U_K^{(1)} \to K$就是**p进对数**。对于级数$x^n/n!$，第二个公式给出$v(x^n/n!) \geq v(x) + (n - 1)\bigl( v(x) - \frac e{p - 1} \bigr)$。所以级数
$$ \exp x = \sum_{n \geq 0} \frac{x^n}{n!} , \qquad v(x) > \frac e{p - 1} , $$ {#eq:lcdv-exp}
收敛，它定义了**p进指数**。在$\mathbb{Q}_p$上，当$p$为奇数时，它对$p\mathbb{Z}_p$有定义；当$p = 2$时，它对$4\mathbb{Z}_2$有定义。

@fig:lcdv-logarithm展示了对数级数各项的赋值。除以$n$会去掉下标为$p$的倍数的那些项的位，但直线$n\,v(x)$增长得比每次损失都快。

::: figure fig:lcdv-logarithm {fig=t5-lcdv-logarithm width=0.95}
各项$x^n/n$的赋值$n\,v(x) - v(n)$随$n$的变化。左图：$\mathbb{Q}_5$，$v(x) = 1$。第一项的赋值最小，其他项都达不到。右图：$\mathbb{Q}_2$，$v(x) = 1$。第$n = 1$项和第$n = 2$项的赋值都是$1$，它们可能相消。
:::

::: theorem thm:lcdv-log-exp (对数与指数) {lean="none: Mathlib has no p-adic logarithm and no p-adic exponential"}
1. $\log: U_K^{(1)} \to K$是连续同态：$\log(uw) = \log u + \log w$。
2. 对每个整数$n > \frac e{p - 1}$，对数是拓扑群的同构$U_K^{(n)} \to \mathfrak{m}_K^n$，其逆为$\exp$。对$u \in U_K^{(n)}$，我们有$v(\log u) = v(u - 1)$。
3. $\log$在$U_K^{(1)}$上的核是$K$中所有阶为$p$的幂的单位根组成的群。
:::

::: proof
**计划。** $\log$和$\exp$的规则，是关于$\mathbb{Q}$上形式幂级数的恒等式。我们证明可以把$K$中的元素代入其中，因为所有项都趋于$0$，并且可以按任意顺序求和。

**第 1 部分，乘积法则。**在环$\mathbb{Q}[[X, Y]]$中，我们有
$$ \log(1 + X) + \log(1 + Y) = \log(1 + Z) , \qquad Z = X + Y + XY . $$ {#eq:lcdv-formal-log}
对于$X = 0$，两边都等于$\log(1 + Y)$；对于$X$，两边的导数分别是$\frac1{1 + X}$和$\frac{1 + Y}{(1 + X)(1 + Y)}$。所以两边相等。现在令$x, y \in \mathfrak{m}_K$，并令$z = x + y + xy$。我们有
$$ \frac{z^n}n = \sum_{i, j} \frac{c_{ij}^{(n)}}n\,x^iy^j , \qquad c_{ij}^{(n)} \in \mathbb{Z} , \qquad c_{ij}^{(n)} = 0 \text{ except for } n \leq i + j \leq 2n . $$
每一项的估值都至少是$i + j - e\log_p n \geq n - e\log_p n$。对每个界，只有有限多个三元组$(n, i, j)$给出估值低于它的项。由@lem:lcmp-double-series可知，可以先对$n$求和。$x^iy^j$的系数就变成了@eq:lcdv-formal-log中它的系数。因此$\log((1 + x)(1 + y)) = \log(1 + x) + \log(1 + y)$。

**对数的大小。** 设$x \in K$，且$m = v(x) > \frac e{p - 1}$。对$j \geq 2$，引理给出
$$ v\Bigl( \frac{x^j}j \Bigr) \geq jm - \frac{e(j - 1)}{p - 1} = m + (j - 1)\Bigl( m - \frac e{p - 1} \Bigr) > m . $$ {#eq:lcdv-log-size}
所以对数的首项最大，且$v(\log(1 + x)) = m$。这是第二部分的第二个命题。它表明$\log$在$U_K^{(n)}$上是单射，并将其映射到$\mathfrak{m}_K^n$。它表明$\log$在$1$处连续，而一个在$1$处连续的同态也是连续的。

**第2部分：反函数。** 设$\delta = m - \frac e{p - 1} > 0$，且$m = v(x) \geq n$。级数$y = \exp x - 1$的各项满足
$$ v\Bigl( \frac{x^j}{j!} \Bigr) \geq m + (j - 1)\delta \qquad (j \geq 1) , $$ {#eq:lcdv-exp-size}
所以$\exp x \in U_K^{(n)}$。在$\mathbb{Q}[[X]]$中有$\log(\exp X) = X$，因为两边常数项都是$0$，导数都是$1$。为了把$x$代入这个恒等式，我们展开
$$ \frac{y^r}r = \sum_{j_1, \dots, j_r \geq 1} \frac1r \prod_{i = 1}^r \frac{x^{j_i}}{j_i!} . $$
设 $J = j_1 + \dots + j_r$。由 @eq:lcdv-exp-size及引理的第一个界可知，此类项至少具有估值
$$ rm + (J - r)\delta - \frac{e(r - 1)}{p - 1} = m + (J - 1)\delta . $$
给定$J$的元组只有有限多个。所以各项趋于$0$，可以按任意顺序求和，并且$\log(\exp x) = x$成立。所以$\log$把$U_K^{(n)}$映满$\mathfrak{m}_K^n$，它的逆映射是$\exp$。逆映射是连续的，因为$v(\exp x - 1) = v(x)$。

**第3部分。** 若$\zeta \in U_K^{(1)}$具有有限阶$m$，则$m\log\zeta = \log 1 = 0$，因此$\log\zeta = 0$。反之，设$\log u = 0$，且$u \in U_K^{(1)}$。由@lem:lcdv-p-power可知，$p$次幂会提升层级，所以对某个$s$以及第2部分中的$n$，有$u^{p^s} \in U_K^{(n)}$。而$u^{p^s}$的对数是$p^s\log u = 0$，并且$\log$在$U_K^{(n)}$上是单射。所以$u^{p^s} = 1$。阶为$p$的幂的单位根属于$U_K^{(1)}$，因为$k^\times$中没有阶为$p$的元素。
:::

因为$\exp$是同态的逆，所以在其定义域上有$\exp(x + y) = \exp x\exp y$。

::: example ex:lcdv-log-six (6在$\mathbb{Q}_5$中的对数)
取$x = 5$时，各项依次是$5$、$-\frac{25}2$、$\frac{125}3$、$-\frac{625}4$、$\frac{5^5}5 = 5^4$，等等。它们的估值是$1, 2, 3, 4, 4, 6, 7, \ldots$。所以模$5^6$时，五项就够了。和为
$$ \log 6 = 0 + 1 \cdot 5 + 2 \cdot 5^2 + 4 \cdot 5^3 + 2 \cdot 5^4 + 0 \cdot 5^5 + \cdots $$
特别地，$\log 6 \equiv 55 \pmod{125}$。规则$v(\log u) = v(u - 1)$成立，因为两边都等于$1$。对于$6^5$，对数是$5\log 6$，这解释了@sec:lcdv-opening的表格：$v(6^{5^n} - 1) = v(5^n\log 6) = n + 1$。
:::

::: example ex:lcdv-log-minus-one (总和为0的级数)
在$\mathbb{Q}_2$中，单位$-1 = 1 - 2$是单位根，所以$\log(-1) = 0$。该级数为
$$ 0 = -\log(-1) = 2 + \frac{2^2}2 + \frac{2^3}3 + \frac{2^4}4 + \cdots $$ {#eq:lcdv-two-series}
所以有理数$\sum_{n \leq N} 2^n/n$能被$2$的高次幂整除。对于$N = 10$、$20$和$39$，$2$的指数分别是$10$、$21$和$37$。任何有限和都不等于$0$，因为各项都是正实数。这是关于普通分数的命题，不用$\mathbb{Q}_2$不容易看出来。
:::

::: pitfall pit:lcdv-domains (定义域不同)
对数对$v(u - 1) > 0$有定义，指数函数只对$v(x) > \frac e{p - 1}$有定义。在$\mathbb{Q}_2$中，数$\log 3$有定义，它的估值是$2$。所以$\exp(\log 3)$有定义，但它等于$-3$而不是$3$：我们有$\log(-3) = \log(-1) + \log 3 = \log 3$和$-3 \in 1 + 4\mathbb{Z}_2$。公式$\exp(\log u) = u$只在满足$U_K^{(n)}$的$n > \frac e{p - 1}$上成立。$\exp 1$的级数在$\mathbb{Q}_p$中不收敛（@exr:padl-exponential）。
:::

::: check chk:lcdv-logarithm
1. 对于哪些$x \in \mathbb{Q}_3$，$\exp x$有定义？对于哪些$u$，$\log u$有定义？
2. 级数的多少项在$\mathbb{Q}_7$中模$7^4$给出$\log 8$？
3. 在$\mathbb{Q}_5$中模$125$计算$\log 11$。哪个模$25$的$a$满足$6^a \equiv 11 \pmod{125}$？
:::
