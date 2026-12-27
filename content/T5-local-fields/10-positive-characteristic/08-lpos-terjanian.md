---
title: 一个十八变量的形式
---

埃米尔·阿廷料想$\mathbb{Q}_p$是一个$C_2$域。证据很充分。对于$d = 2$，哈塞以来就已知道；1952年，刘易斯证明了$d = 3$的情形[@lewis1952]。1966年，捷尔吉安写出了一个次数为$4$、在$\mathbb{Q}_2$上、有$18 > 4^2$个变量的形式，它没有非平凡零点[@terjanian1966]。要检验它，我们只需看模$16$的剩余。

## 捷尔吉安的形式

我们从三个变量的一个$4$次形式开始：
$$ h(x, y, z) = x^2yz + xy^2z + xyz^2 + x^2y^2 + y^2z^2 + z^2x^2 - x^4 - y^4 - z^4 . $$ {#eq:lpos-terjanian-block}

::: lemma lem:lpos-terjanian (块的剩余) {lean="none: the proof is long and is left to a later pass"}
设 $x, y, z \in \mathbb{Z}_2$。若其中至少一个为奇数，则 $h(x, y, z) \equiv 3 \pmod 4$。若三个均为偶数，则 $h(x, y, z) \equiv 0 \pmod{16}$。
:::

::: proof
第二个结论由次数$4$即可看出。对于第一个，我们写出$h = xyz(x + y + z) + (x^2y^2 + y^2z^2 + z^2x^2) - (x^4 + y^4 + z^4)$。奇数的平方模$4$为$1$，偶数的平方为$0$。该形式关于$x$、$y$和$z$对称，所以只有奇数项的个数才是重要的。

- *一个是奇数。* 此时$xyz$能被$4$整除，且$h \equiv 0 + 0 - 1 = -1$。
- *两个是奇数，设为$x$和$y$。* 此时$z$和$x + y + z$是偶数，第一项能被$4$整除。所以$h \equiv 0 + 1 - 2 = -1$。
- *三个都是奇数。* 每个数模$4$为$1$或$-1$。若其中偶数个为$-1$，则$xyz \equiv 1$且$x + y + z \equiv 3$。若其中奇数个为$-1$，则$xyz \equiv -1$且$x + y + z \equiv 1$。两种情况下乘积均为$-1$。所以$h \equiv -1 + 3 - 3 = -1$。
:::

三个块给出一个九元形式，再加上它分别乘以因子$1$和$4$的两个副本，便得到$18$个变量（@fig:lpos-terjanian）：
$$ \begin{aligned} f(x_1, \dots, x_9) &= h(x_1, x_2, x_3) + h(x_4, x_5, x_6) + h(x_7, x_8, x_9) , \\ F(x_1, \dots, x_{18}) &= f(x_1, \dots, x_9) + 4f(x_{10}, \dots, x_{18}) . \end{aligned} $$ {#eq:lpos-terjanian}

::: theorem thm:lpos-terjanian (捷尔吉安的形式) {lean="none: the proof needs the lemma on the residues of the block, which this library has not stated yet"}
次数为$4$、有$18$个变量的形式$F$在$\mathbb{Q}_2$中只有平凡零点。所以$\mathbb{Q}_2$不是$C_2$域。
:::

::: proof
先看$f$在$\mathbb{Z}_2^9$中至少有一个奇数项的点的取值。设$k$为含奇数项的块的个数，故$1 \leq k \leq 3$。由引理，$f \equiv 3k \pmod 4$，而这只能是$3$、$2$或$1$。所以$f \not\equiv 0 \pmod 4$。

假设$F$有非平凡零点。将它乘以$2$的某个幂，得到零点$(u, v)$，其中$u, v \in \mathbb{Z}_2^9$，且至少有一个奇数项。模$4$有$0 = F(u, v) \equiv f(u)$，所以$u$的各项都是偶数。于是$f(u)$能被$16$整除。从而$4f(v) = -f(u)$能被$16$整除，$f(v)$能被$4$整除。所以$v$的各项也都是偶数，矛盾。
:::

::: figure fig:lpos-terjanian {fig=t5-lpos-terjanian width=0.95}
捷尔吉安形式用六个块组成的$18$元形式。上面三个块带因子$1$，下面三个块带因子$4$。含奇数项的块模$4$给出$3$，各项全为偶数的块模$16$给出$0$。三个块不足以回到模$4$的$0$，四个块则可以。
:::

这里有两个事实相互配合。奇数的平方模$4$为$1$，所以在含奇数项的点上，$h$模$4$只有一个取值。而若各项全为偶数，$f$的值会跃升为$16$的倍数。这为带因子$4$的第二个副本留出余地。下一个例子说明这样能走多远。

::: example ex:lpos-more-copies (为何不能更多副本？)
若用四个块，$f$在含奇数项的点上取值$4 \cdot 3 \equiv 0 \pmod 4$，证明便失效。加第三个副本$16f$也会失效。对于偶数$u$，有$f(u) = 16f(\frac u2)$。这与第三个副本处于同一层次，两者合起来有六个块。所以这个方法止于$3 \cdot 3 \cdot 2 = 18$个变量。对于$\mathbb{F}_2((t))$，次数为$4$、有$17$个变量的形式由@thm:lpos-lang有非平凡零点。
:::

## 几乎所有的素数

阿廷猜想不成立，但离事实并不太远。

::: theorem thm:lpos-ax-kochen (阿克森-科兴定理（不加证明地叙述）) {lean="none: the book states this result without a proof"}
对于每一个$d \geq 1$，都存在一个有限的素数集合$S_d$，具有如下性质：如果$p \notin S_d$，那么在$\mathbb{Q}_p$上次数为$d$、且变量个数超过$d^2$的多项式形式，必在$\mathbb{Q}_p$中有一个非平凡零点。
:::

阿克森和科兴于1965年证明了这一点[@axkochen1965]，比捷尔吉安的例子早一年。证明来自逻辑。它把所有$p$下的域$\mathbb{Q}_p$和域$\mathbb{F}_p((t))$同时加以比较。关于带赋值的域的、可用一阶语言表达的陈述，在几乎所有$p$下于$\mathbb{Q}_p$中成立，当且仅当它在几乎所有$p$下于$\mathbb{F}_p((t))$中成立。对固定的$d$，陈述“每个次数为$d$、有$d^2 + 1$个变量的形式都有非平凡零点”属于此类。在$\mathbb{F}_p((t))$中，由@thm:lpos-lang知它对所有$p$成立。集合$S_2$为空集，$S_3$也是空集。我们已经看到$2 \in S_4$。

所以，当$p$增大时，剩余域为$\mathbb{F}_p$的两个域族越来越相像。对固定的$p$，它们还在第二个方面变得相像。

## 所有次数的根

在$\mathbb{Q}_p$中，我们添入$p$的一个$p$次根，再添入这个根的$p$次根，如此继续。在$\mathbb{F}_p((t))$中，我们对$t$做同样的事。令
$$ K_\infty = \bigcup_n \mathbb{Q}_p(p^{1/p^n}) , \qquad E_\infty = \bigcup_n \mathbb{F}_p((t))(t^{1/p^n}) . $$ {#eq:lpos-towers}
这里$p^{1/p^{n + 1}}$是$x^p = p^{1/p^n}$的一个根，同样地，$t$也是如此。

::: example ex:lpos-same-residue-rings (模$p$和模$t$的同构环)
多项式$x^{p^n} - p$是艾森斯坦多项式。因此，由@thm:lunr-eisenstein，$\mathbb{Q}_p(p^{1/p^n})$的整数环是$\mathbb{Z}_p[x]/(x^{p^n} - p)$。同理，$\mathbb{F}_p((t))(t^{1/p^n})$的整数环是$\mathbb{F}_p[[t]][x]/(x^{p^n} - t)$。我们把第一个环除以$p$，把第二个环除以$t$：
$$ \mathbb{Z}_p[x]/(x^{p^n} - p,\ p) \cong \mathbb{F}_p[x]/(x^{p^n}) \cong \mathbb{F}_p[[t]][x]/(x^{p^n} - t,\ t) . $$
所以这两个环是同构的。对于$n = 0$，这只说明剩余域相同。对于更大的$n$，公共部分$\mathbb{F}_p[x]/(x^{p^n})$是幂级数环的一长段。
:::

在极限情况下，公共部分决定了所有有限扩张。

::: theorem thm:lpos-fontaine-wintenberger (方丹和温滕贝格定理（不加证明）) {lean="none: the book states this result without a proof"}
$K_\infty$与$E_\infty$的绝对伽罗瓦群作为拓扑群是同构的。
:::

这个定理出自1979年 [@fontainewintenberger1979]。 $E_\infty$是$\mathbb{F}_p((t))$的纯不可分扩张，且这两个域的绝对伽罗瓦群相同。因此，$\mathbb{F}_p((t))$的群是$\mathbb{Q}_p$的群的闭子群。2012年，舒尔茨将这一比较从域推广到空间，称之为“倾斜”[@scholze2012]。T14包含这一理论。@prop:lwit-tilt的环$R$是其第一步。

::: check chk:lpos-terjanian
1. 计算 $h(1, 0, 0)$、$h(1, 1, 0)$、$h(1, 1, 1)$ 和 $h(1, 1, -1)$。
2. 九元式$f$在$\mathbb{Q}_2$中是否有非平凡零点？在$\mathbb{R}$中呢？
3. $\mathbb{R}$是否是某个$r$的$C_r$域？
:::
