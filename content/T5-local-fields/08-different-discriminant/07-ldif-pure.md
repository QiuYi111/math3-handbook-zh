---
title: 素数次的纯域
---

T2 费了一番功夫，求出了$\mathbb{Q}(\sqrt[3]m)$的整数。对于$\sqrt[5]m$或$\sqrt[7]m$，求整基是一项很长的计算。现在，判别式可以一次对所有奇素数轻松求出。

::: theorem thm:ldif-pure (素数次数纯域的判别式) {lean="none: the proof is long and is left to a later pass"}
设$p$为奇素数，设$m > 1$是不被任何素数的$p$次幂整除的整数。设$E = \mathbb{Q}(\sqrt[p]m)$。则$[E : \mathbb{Q}] = p$，
$$ d_E = (-1)^{\frac{p - 1}2}\, p^s \prod_{q \mid m,\ q \neq p} q^{p - 1} , \qquad s = \begin{cases} 2p - 1 & \text{if } p \mid m , \\ p - 2 & \text{if } p \nmid m \text{ and } m^{p - 1} \equiv 1 \pmod{p^2} , \\ p & \text{otherwise.} \end{cases} $$ {#eq:ldif-pure}
:::

::: proof
设$a = \sqrt[p]m$，$h(x) = x^p - m$。

*整除$m$的素数$q$。* 设$r = v_q(m)$，因此$1 \leq r \leq p - 1$。$h(x)$在$\mathbb{Q}_q$上的牛顿多边形有一条斜率为$-\frac rp$的边，且该分数已约分。因此每个根的赋值都是$\frac rp$，$\mathbb{Q}_q(a)$是次数为$p$的全分歧扩张。特别地，$h(x)$在$\mathbb{Q}_q$上和$\mathbb{Q}$上不可约。这样的素数确实存在，因为$m > 1$。若$q \neq p$，则该扩张是驯顺的，并由@thm:ldif-exponent得到$d = p - 1$。

*$q = p$的情形。* 选取整数$u, w \geq 0$，满足$ur - wp = 1$。元素$\Pi = \frac{a^u}{p^w}$的赋值是$v_p(\Pi) = \frac{ur}p - w = \frac1p$。因此它是素元，$\Pi^p = \frac{m^u}{p^{wp}} = c$是赋值$v_p(c) = 1$的数。$\Pi$的最小多项式是$x^p - c$。在@eq:ldif-eisenstein中，只有$i = p$这一项是有限的，并且$d = p + p - 1 = 2p - 1$。

$p \nmid m$与$m^{p - 1} \equiv 1 \pmod{p^2}$的情形。当$p$为奇数时，映射$u \mapsto u^p$是$1 + p\mathbb{Z}_p$到$1 + p^2\mathbb{Z}_p$的同构，由@lem:lcdv-p-power的第2部分及$n = 1 > \frac1{p - 1}$可知。因此存在$u \in \mathbb{Z}_p$使得$m^{p - 1} = u^p$成立，且$m = m^p/m^{p - 1} = c^p$以单位$c = \frac mu$表示。取一个阶为$p$的单位根$\zeta$，可得
$$ x^p - m = (x - c) \cdot \prod_{j = 1}^{p - 1}(x - c\zeta^j) . $$
由@thm:lunr-cyclotomic可知，数$c\zeta^j$在$\mathbb{Q}_p$上共轭。因此，$E$在$p$上的完成为$\mathbb{Q}_p$和$\mathbb{Q}_p(\zeta)$。第二个是驯顺的，具有$e = p - 1$和$f = 1$，并且$s = p - 2$。

$p \nmid m$和$m^{p - 1} \not\equiv 1 \pmod{p^2}$的情况。我们考虑
$$ h(x + m) = x^p + \sum_{i = 1}^{p - 1} \binom pi m^{p - i}x^i + m^p - m . $$ {#eq:ldif-pure-shift}
常数项$m(m^{p - 1} - 1)$能被$p$整除，但不能被$p^2$整除。除$x^p$外，其余系数都被$p$整除。所以这是艾森斯坦多项式。$x$的系数是$pm^{p - 1}$，其赋值为$1$。在@eq:ldif-eisenstein中，$i = 1$那一项是$p$，其余各项都更大。故$d = p$。

*其他素数。* $x^p - m$的判别式是$\pm p^pm^{p - 1}$。因此，不整除$pm$的素数不分歧。

*符号。* 该域有一个实嵌入和$\frac{p - 1}2$对复嵌入。由@prop:nrmd-sign可知，符号是$(-1)^{\frac{p - 1}2}$。
:::

对于$p = 3$，该定理是@prop:nrmd-pure-cubic。此时情形$s = 1$就是情形$m \equiv \pm1 \pmod 9$，而这就是条件$m^2 \equiv 1 \pmod 9$。@fig:ldif-pure给出了小$m$时的指数。

::: figure fig:ldif-pure {fig=t5-ldif-pure width=0.95}
对于从$2$到$60$的无立方因子$m$，$3$在$\mathbb{Q}(\sqrt[3]m)$的判别式中的指数。若$3$整除$m$，则该指数为$5$；若为$m \equiv \pm1 \pmod 9$，则为$1$；对其余的$m$，则为$3$。空心点是指数为$1$的点。该模式以$9$为周期，只是在$8$和$27$的倍数处有缺口。
:::

::: example ex:ldif-fifth-root-seven (域 $\mathbb{Q}(\sqrt[5]7)$)
设$p = 5$，$m = 7$。我们有$7^2 = 49 \equiv -1 \pmod{25}$，所以$7^4 \equiv 1 \pmod{25}$。数$7$在$\mathbb{Z}_5$中是五次方。所以$s = 3$，并且
$$ d_E = 5^3 \cdot 7^4 = 300125 . $$
$x^5 - 7$的判别式是$5^5 \cdot 7^4$。所以$\mathbb{Z}[\sqrt[5]7]$在$\mathcal{O}_E$中的指数是$5$。对于$m = 2$，我们有$2^4 = 16$，且$16 \not\equiv 1 \pmod{25}$。因此$\mathbb{Q}(\sqrt[5]2)$的判别式是$5^5 \cdot 2^4 = 50000$，其整数环是$\mathbb{Z}[\sqrt[5]2]$。
:::

条件$m^{p - 1} \equiv 1 \pmod{p^2}$是罕见的情形。固定$p$后，该条件对模$p^2$的$p(p - 1)$个单位类中的$p - 1$个成立，因为这些类构成循环群$(\mathbb{Z}/p^2)^\times$。对于$m = 2$，具有这一性质的最小素数$p$是$1093$，下一个是$3511$。所以$1093$在$\mathbb{Q}(\sqrt[1093]2)$的判别式中的指数是$1091$，而对所有更小的奇素数，$p$在$\mathbb{Q}(\sqrt[p]2)$的判别式中的指数是$p$。

::: pitfall pit:ldif-pure (三个假设)
数$m$不能含$p$次幂因子。如果有，先除以它：$\mathbb{Q}(\sqrt[3]{54}) = \mathbb{Q}(\sqrt[3]2)$。次数必须是素数：对$x^4 - m$，斜率可以是$-\frac24$，此时扩张不必全分歧。并且$p$必须是奇数：对$p = 2$，$1 + 2\mathbb{Z}_2$上的映射$u \mapsto u^2$不是到$1 + 4\mathbb{Z}_2$的同构，而二次域另有模$4$的规则。
:::

::: check chk:ldif-pure
1. 计算$\mathbb{Q}(\sqrt[7]2)$和$\mathbb{Q}(\sqrt[5]{10})$的判别式。
2. 求所有满足$2 \leq m < 25$的$m$，使得$5$在$\mathbb{Q}(\sqrt[5]m)$的判别式中的指数为$3$。
3. 对于哪些奇素数$p$以及哪些$m$，$\mathbb{Z}[\sqrt[p]m]$是$\mathbb{Q}(\sqrt[p]m)$的整数环？
:::
