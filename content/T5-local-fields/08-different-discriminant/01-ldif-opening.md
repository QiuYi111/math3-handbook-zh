---
title: 分成三个局部部分的判别式
---

设$h(x) = x^3 - 10$和$E = \mathbb{Q}(\sqrt[3]{10})$。$x^3 - m$的判别式为$-27m^2$，所以
$$ \operatorname{disc}h = -2700 = -2^2 \cdot 3^3 \cdot 5^2 , \qquad d_E = -300 = -2^2 \cdot 3 \cdot 5^2 . $$ {#eq:ldif-opening}
第二个数在@prop:nrmd-pure-cubic中，因为$10 \equiv 1 \pmod 9$。在T2中，其证明需要一个整基，而这里的基含有奇怪的数$\frac13(1 + \sqrt[3]{10} + \sqrt[3]{10}^{\,2})$。现在我们转而考察$E$的完备化。它们位于@ex:lext-cube-root-ten中。

*素数 $2$ 和 $5$。* 在 $\mathbb{Q}_2$ 上以及在 $\mathbb{Q}_5$ 上，多项式 $x^3 - 10$ 是一个艾森斯坦多项式。因此存在一个完备化 $L$，且 $\mathcal{O}_L = \mathbb{Z}_p[\sqrt[3]{10}]$ 由 @thm:lunr-eisenstein 得到。这个环的基 $1, x, x^2$ 的判别式为 $-2700$。这给出了 $p = 2$ 和 $p = 5$ 的指数 $2$。

*素数$3$。* 这里$10 = c^3$，其中$c \in \mathbb{Z}_3$。所以
$$ x^3 - 10 = (x - c)(x^2 + cx + c^2) , $$ {#eq:ldif-opening-three}
有两个完备化：$\mathbb{Q}_3$和$\mathbb{Q}_3(\zeta_3)$。二次因式的判别式为$c^2 - 4c^2 = -3c^2$，且$c$是单位。因此第二个完备化给出的指数是$1$。第一个给出的指数是$0$。

但该多项式的指数为$3$。另外的因子$3$在哪里？这个二次因式在$c$处的值是$3c^2$。乘积$h_1h_2$的判别式等于$\operatorname{disc}(h_1)\operatorname{disc}(h_2)$乘以$h_1(x)$的任一根与$h_2(x)$的任一根之间所有差的乘积的平方。这个平方是$(3c^2)^2 = 9c^4$。所以
$$ -2700 = 1 \cdot (-3c^2) \cdot 9c^4 . $$
因子$9$不属于这两个域中的任何一个。这表示两个因式的根彼此接近，也就是说，$x^3 - 10$对素数$3$而言是不好的多项式。

*其他素数。* 对于$p \neq 2, 3, 5$，判别式$-2700$是$\mathbb{Z}_p$中的单位，指数为$0$。

把各个域的指数汇总，得到$2^2 \cdot 3 \cdot 5^2 = 300$。这就是$\lvert d_E \rvert$。这一计算提示我们可以编写一个程序。

1. 定义$\mathbb{Q}_p$的扩张的判别式，并找出它的规律（@sec:ldif-different）。
2. 从一个多项式（@sec:ldif-derivative）或从Galois群（@sec:ldif-hilbert）来计算它。它最大能有多大（@sec:ldif-exponent）？
3. 证明$\lvert d_E \rvert$总是各局部部分（@sec:ldif-local-global）的乘积，并将此用于整族域（@sec:ldif-pure，@sec:ldif-finite）。

::: check chk:ldif-opening
1. 对$x^3 - 2$做同样的计算。哪些素数会出现，对$p = 3$使用哪个多项式？
2. 设$m \equiv \pm1 \pmod 9$无平方因子，且$m > 1$。$\mathbb{Q}(\sqrt[3]m)$的判别式被$3$的哪个幂整除？$x^3 - m$的判别式又被哪个幂整除？
3. 求$\mathbb{Q}(\sqrt{-5})$的判别式的局部部分。
:::
