---
title: 从局部到整体
---

现在设$E/F$是数域扩张。设$\mathfrak{P}$是$E$的一个素理想，位于$F$的素理想$\mathfrak{p}$之上，$E_\mathfrak{P}$和$F_\mathfrak{p}$是对应的完备化，整数环分别为$\mathcal{O}_\mathfrak{P}$和$\mathcal{O}_\mathfrak{p}$。T2 用$E/F$的迹定义了不同理想$\mathfrak{D}_{E/F}$（@def:ramk-different）。我们将证明，它在$\mathfrak{P}$处的指数只依赖于扩张$E_\mathfrak{P}/F_\mathfrak{p}$。

::: theorem thm:ldif-local-global (不同理想是局部概念) {lean="none: Mathlib has the different, but not its compatibility with completion"}
1. 对$E$的每个素理想$\mathfrak{P}$，$\mathfrak{P}$在$\mathfrak{D}_{E/F}$中的指数为$d(E_\mathfrak{P}/F_\mathfrak{p})$。也就是说，$\mathfrak{D}_{E/F}\mathcal{O}_\mathfrak{P} = \mathfrak{D}_{E_\mathfrak{P}/F_\mathfrak{p}}$。
2. 当$F = \mathbb{Q}$时，我们有
$$ \lvert d_E \rvert = \prod_p p^{s_p} , \qquad s_p = \sum_{\mathfrak{P} \mid p} f(\mathfrak{P}/p)\,d(E_\mathfrak{P}/\mathbb{Q}_p) = \sum_{\mathfrak{P} \mid p} v_p(\mathfrak{d}_{E_\mathfrak{P}/\mathbb{Q}_p}) . $$ {#eq:ldif-local-global}
:::

::: proof
*第一部分.* 设$\mathfrak{P}^m$为$\mathfrak{P}$在$\mathfrak{D}_{E/F}$中的幂次，并记$d = d(E_\mathfrak{P}/F_\mathfrak{p})$。我们利用$E/F$的迹等于各局部迹之和这一事实：$\operatorname{Tr}_{E/F}(z) = \sum_{\mathfrak{Q} \mid \mathfrak{p}} \operatorname{Tr}_{E_\mathfrak{Q}/F_\mathfrak{p}}(z)$对所有$z \in E$成立（@cor:lext-local-norm）。

*$m \leq d$.* 理想$\mathfrak{D}_{E/F}^{-1} = \mathcal{O}_E^\vee$中有一个元素$x$，满足$v_\mathfrak{P}(x) = -m$。我们证明$x$属于$\mathcal{O}_\mathfrak{P}$的对偶。设$y \in \mathcal{O}_\mathfrak{P}$。由@prop:dede-crt，存在$z \in \mathcal{O}_E$，使它在$E_\mathfrak{P}$中接近$y$，并对每个其他$\mathfrak{Q} \mid \mathfrak{p}$，在$E_\mathfrak{Q}$中接近$0$。我们取它足够接近，使得对所有这些$\mathfrak{Q}$，都有$x(z - y)$属于$\mathcal{O}_\mathfrak{P}$，且$xz$属于$\mathcal{O}_\mathfrak{Q}$。于是
$$ \operatorname{Tr}_{E_\mathfrak{P}/F_\mathfrak{p}}(xy) = \operatorname{Tr}_{E/F}(xz) - \operatorname{Tr}_{E_\mathfrak{P}/F_\mathfrak{p}}(x(z - y)) - \sum_{\mathfrak{Q} \neq \mathfrak{P}} \operatorname{Tr}_{E_\mathfrak{Q}/F_\mathfrak{p}}(xz) . $$
右边的所有项都在$\mathcal{O}_\mathfrak{p}$中，第一项是因为$x \in \mathcal{O}_E^\vee$。

*$d \leq m$.* 由@prop:dede-crt，存在$x \in \mathfrak{P}^{-d}$，满足$v_\mathfrak{P}(x) = -d$。于是对所有其他的$E$的素理想$\mathfrak{Q}$，有$v_\mathfrak{Q}(x) \geq 0$。设$y \in \mathcal{O}_E$。在$F$的素理想$\mathfrak{q}$处，元素$\operatorname{Tr}_{E/F}(xy)$是局部迹之和。在$\mathfrak{Q} \neq \mathfrak{P}$处的那些迹是整数，因为$xy$是整数。在$\mathfrak{P}$处的那个迹是整数，因为$x$属于$\mathcal{O}_\mathfrak{P}$的对偶。因此$\operatorname{Tr}_{E/F}(xy)$在$F$的每个素理想处都是整数，即它属于$\mathcal{O}_F$。故$x \in \mathcal{O}_E^\vee = \mathfrak{D}_{E/F}^{-1}$，且$-d \geq -m$。

*第二部分.* 由@thm:ramk-different-norm可知，$\lvert d_E \rvert$的范数是$\mathfrak{D}_{E/\mathbb{Q}}$。$\mathfrak{P}$的范数是$p^{f(\mathfrak{P}/p)}$。这给出了$s_p$的第一个公式，第二个公式是@prop:ldif-rules的第一部分。
:::

该定理将关于完备域的结果转化为关于数域的结果。例如，@thm:ldif-exponent说明数域的差中$\mathfrak{P}$的指数至多为$e - 1 + e\,v_p(e)$。T2仅有下界。

要用这个定理，我们需要完备化。若$E = \mathbb{Q}(a)$，且$h(x)$是$a$的最小多项式，则完备化来自$h(x)$在$\mathbb{Q}_p$上的因式分解。该多项式也给出了指数的上界。

::: corollary cor:ldif-factors (多项式的因式) {lean="none: the proof needs the local form of the different, which Mathlib does not have"}
设$a \in \mathcal{O}_E$且$E = \mathbb{Q}(a)$，并设$h = h_1 \cdots h_g$是它的最小多项式在$\mathbb{Q}_p$上分解为首一不可约多项式的分解。设$L_j = \mathbb{Q}_p[x]/(h_j)$。则
$$ v_p(d_E) = \sum_{j = 1}^g v_p(\mathfrak{d}_{L_j/\mathbb{Q}_p}) , \qquad v_p(\operatorname{disc}h) = \sum_{j = 1}^g v_p(\operatorname{disc}h_j) + 2\sum_{i < j} v_p(\operatorname{Res}(h_i, h_j)) . $$ {#eq:ldif-factors}
这里$\operatorname{Res}(h_i, h_j)$是两个多项式的结果式。
:::

::: proof
第一个公式就是该定理，因为$L_j$是$E$在$p$上的完备化（@thm:lext-tensor）。对于第二个公式，把$\operatorname{disc}h$写成所有$(\alpha - \beta)^2$的乘积，取遍$h(x)$的各对根。同一因子$h_j(x)$内部的根对给出$\operatorname{disc}h_j$。一个根在$h_i(x)$中、另一个根在$h_j(x)$中的根对给出$\operatorname{Res}(h_i, h_j)^2$。
:::

由@thm:nrmd-index，$\operatorname{disc}h$是$d_E$乘以一个整数的平方。因此$v_p(\operatorname{disc}h) - v_p(d_E)$是偶数且非负。

素数过度整除$\operatorname{disc}h$可能有两个原因。某个因子$\mathbb{Z}_p[x]/(h_j)$的环可能太小，或者不同因子的根可能彼此接近。

::: example ex:ldif-cube-root-ten ($\mathbb{Q}(\sqrt[3]{10})$的所有素理想)
对$p = 2$和$p = 5$，有一个位，其$e = 3$和$f = 1$。它是驯的，因此$d = 2$。对$p = 3$，各个位的$e = 1$和$e = 2$。它们都是驯的，其$d = 0$和$d = 1$。对$p = 7$，有一个位，其$f = 3$和$d = 0$。@fig:ldif-local-global显示了这些位。因此$\lvert d_E \rvert = 2^2 \cdot 3 \cdot 5^2 = 300$。不需要导数，也不需要整基，只需要$e$和$f$。
:::

::: figure fig:ldif-local-global {fig=t5-ldif-local-global width=0.95}
$E = \mathbb{Q}(\sqrt[3]{10})$在$2$、$3$、$5$和$7$上的位。每个方框是一个完备化域，标有它的数值$e$、$f$和$d$。宽度是次数$ef$。一行中各$f \cdot d$之和是$p$在$d_E = -300$中的指数。
:::

::: example ex:ldif-dedekind (戴德金的三次域)
第三章从$P(x) = x^3 + x^2 - 2x + 8$开始，其判别式为$-2012 = -4 \cdot 503$。对于根的域$E$，因子$4$是否是$d_E$的一部分？在$\mathbb{Q}_2$上，该多项式有三个根，其赋值分别为$0$、$1$和$2$。所以$2$上所有完备化都是$\mathbb{Q}_2$，$2$在$d_E$中的指数为$0$。因子$4$来自两个偶根。它们之差的赋值为$1$，其平方是$4$乘以一个单位。

素数$503$恰好整除$\operatorname{disc}P$一次。$503$在$\operatorname{disc}P$与$d_E$中的指数相差偶数，因此$503$恰好整除$d_E$一次。因此$\lvert d_E \rvert = 503$。在 T2 中，这需要 Dedekind 的整基。
:::

::: example ex:ldif-sextic ($x^3 - 2$的分裂域)
设$E = \mathbb{Q}(\zeta_3, \sqrt[3]2)$，次数为$6$。在$3$上有一个位，其$e = 6$，因为@ex:lunr-splitting的完备化次数为$6$。由@ex:ldif-hilbert，其指数为$d = 7$，来自跳跃点$0$和$1$。在$2$上有一个位，其$e = 3$和$f = 2$。它是驯的，因此$d = 2$和$s_2 = 2 \cdot 2 = 4$。所有其他素数都不分歧，因为它们不整除$x^3 - 2$和$x^2 + x + 1$的判别式。因此
$$ \lvert d_E \rvert = 2^4 \cdot 3^7 = 34992 . $$
$E$有三对复嵌入，没有实嵌入，所以由@prop:nrmd-sign得$d_E = -34992$。
:::

::: pitfall pit:ldif-global (判别式的指数是一个和)
$p$在$d_E$中的指数不是某一个局部不同的指数。所有位于$p$之上的位都要计入，每个都带因子$f$。对伽罗瓦域，位于$p$之上的所有位都有相同的$e$、$f$和$d$，指数为$\frac{[E : \mathbb{Q}]}e \cdot d$。对@ex:ldif-sextic和$p = 2$，该值为$\frac63 \cdot 2 = 4$。
:::

::: check chk:ldif-local-global
1. 从$2$和$5$上的完备化求$\mathbb{Q}(i, \sqrt5)$的判别式。
2. 多项式$x^3 - x - 2$的判别式为$-104$。求一个根所在的域$E$的$d_E$。
3. 设$E$由$h(x)$的一个根生成，满足$h(x) \equiv (x - 1)^2(x - 2) \pmod p$和$v_p(\operatorname{disc}h) = 1$。当$p$为奇数时，$E$在$p$上的位是什么？
:::
