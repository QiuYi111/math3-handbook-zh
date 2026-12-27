---
title: 单位群的结构
---

设$K$是剩余域有$q = p^f$个元素的局部域。由@prop:lcmp-units和@prop:lcdv-filtration的第5部分可得
$$ K^\times = \pi^{\mathbb{Z}} \times \mu_{q - 1} \times U_K^{(1)} , $$ {#eq:lcdv-three-parts}
其中$\pi^{\mathbb{Z}}$是$\pi$的幂构成的群，$\mu_{q - 1}$是阶与$p$互素的单位根群。这个单位根群是阶为$q - 1$的循环群。还剩下群$U_K^{(1)}$。我们把它写成一个模。

## 以p进数为指数的幂

::: lemma lem:lcdv-zp-powers (主单位作为$\mathbb{Z}_p$-模) {lean="none: Mathlib has no powers of units near 1 with p-adic exponents"}
设$k$的特征为$p > 0$，设$u \in U_K^{(1)}$，$a \in \mathbb{Z}_p$。若整数$a_j$在$\mathbb{Z}_p$中收敛到$a$，则$u^{a_j}$收敛到一个元素$u^a \in U_K^{(1)}$，它只依赖于$u$和$a$。在这个运算下，$U_K^{(1)}$按乘法记号是一个$\mathbb{Z}_p$-模，并且每个$U_K^{(n)}$都是子模。若$K$的特征为$0$，则$\log(u^a) = a\log u$。
:::

::: proof
由@lem:lcdv-congruence，$u \equiv 1 \pmod \pi$推出$u^{p^s} \equiv 1 \pmod{\pi^{s + 1}}$。若$a_i \equiv a_j \pmod{p^s}$，则$u^{a_i} \equiv u^{a_j} \pmod{\pi^{s + 1}}$。所以该数列收敛，并且极限同为$a$的两个数列给出相同的$u^a$。群$U_K^{(1)}$是闭集，所以它包含极限。以下规则
$$ u^{a + b} = u^au^b , \qquad (uw)^a = u^aw^a , \qquad (u^a)^b = u^{ab} $$ {#eq:lcdv-power-rules}
对整数成立。前两条在取极限时直接成立。对于第三条，设$a_j \to a$，$b_j \to b$为整数。由上面的同余关系，$u^{a_jb_j}$接近$(u^a)^{b_j}$，因为$u^{a_j}$接近$u^a$，而以整数为指数的幂保持同余。每个$U_K^{(n)}$都是闭集。最后一条成立，因为$\log$是连续同态。
:::

若$p$为奇数且$u = 1 + p$在$\mathbb{Q}_p$中，则映射$a \mapsto (1 + p)^a$是同构$\mathbb{Z}_p \to U_K^{(1)}$。确实，$\log$把$U_K^{(1)}$同构地映到$p\mathbb{Z}_p$上，而$\log(1 + p)$的估值是$1$，所以用$\mathbb{Z}_p$去乘它能填满$p\mathbb{Z}_p$。

## 特征0

::: theorem thm:lcdv-units-zero (特征0中的单位) {lean="none: the proof needs the p-adic logarithm, which Mathlib does not have"}
设$K$是特征为$0$的局部域，它在$\mathbb{Q}_p$上的次数为$d$。$K$中阶为$p$的幂的单位根构成有限循环群$\mu_{p^r}$，且
$$ U_K^{(1)} \cong \mu_{p^r} \times \mathbb{Z}_p^d , \qquad K^\times \cong \mathbb{Z} \times \mathbb{Z}/(q - 1) \times \mathbb{Z}/p^r \times \mathbb{Z}_p^d . $$ {#eq:lcdv-units-zero}
第一个是同构$\mathbb{Z}_p$-模，并且两者都是拓扑群的同构。
:::

::: proof
设$n > \frac{e_K}{p - 1}$。由@thm:lcdv-log-exp可知，对数是一个同构$U_K^{(n)} \to \mathfrak{m}_K^n$；由引理可知，它保持$\mathbb{Z}_p$的作用。乘以$\pi^n$是一个$\mathbb{Z}_p$-模的同构$\mathcal{O}_K \to \mathfrak{m}_K^n$，并且由@prop:lcdv-over-qp可得$\mathcal{O}_K \cong \mathbb{Z}_p^d$。所以$U_K^{(n)} \cong \mathbb{Z}_p^d$。

群$U_K^{(1)}/U_K^{(n)}$是有限群。所以$U_K^{(1)}$是有限生成的$\mathbb{Z}_p$-模，由@cor:snf-torsion-split可得$U_K^{(1)} \cong T \times \mathbb{Z}_p^s$，其中$T$是有限生成的挠模。这样的模是有限的，因为它是某个$(\mathbb{Z}/p^N)^l$的商模。我们来比较秩。映射$U_K^{(n)} \to U_K^{(1)}/T$是单射，因为$U_K^{(n)}$没有挠元。所以$d \leq s$。对于$p^N = [U_K^{(1)} : U_K^{(n)}]$，映射$u \mapsto u^{p^N}$把因子$\mathbb{Z}_p^s$嵌入到$U_K^{(n)}$中。所以$s \leq d$。

$T$中的元素就是满足$u^{p^N} = 1$的$u \in U_K^{(1)}$，其中$N$为某个数。由@thm:lcdv-log-exp的第3部分，它们正是$K$中阶为$p$的幂的单位根。$K^\times$的有限子群都是循环群（@prop:fab-field-cyclic）。$\mathbb{Z}_p$-线性映射$\mathbb{Z}_p^d \times T \to U_K^{(1)}$是连续的，而从紧空间到Hausdorff空间的连续双射有连续的逆映射。由@eq:lcdv-three-parts即得关于$K^\times$的结论。
:::

::: corollary cor:lcdv-units-qp ($\mathbb{Q}_p$的单位) {lean="none: the proof needs the p-adic logarithm, which Mathlib does not have"}
当$p$为奇数时，有$\mathbb{Q}_p^\times \cong \mathbb{Z} \times \mathbb{Z}/(p - 1) \times \mathbb{Z}_p$，并且每个单位都可以唯一地写成$\zeta(1 + p)^a$，其中$\zeta \in \mu_{p - 1}$，$a \in \mathbb{Z}_p$。当$p = 2$时，有$\mathbb{Q}_2^\times \cong \mathbb{Z} \times \mathbb{Z}/2 \times \mathbb{Z}_2$，并且每个单位都可以唯一地写成$\pm 5^a$，其中恰好一个符号，$a \in \mathbb{Z}_2$。
:::

::: proof
当$p$为奇数时，上面已经看到$1 + p$生成$U_K^{(1)}$。当$p = 2$时，对数把$1 + 4\mathbb{Z}_2$映满$4\mathbb{Z}_2$，而$\log 5$的估值是$2$。所以$1 + 4\mathbb{Z}_2$是$5^a$的群。$\mathbb{Z}_2$的每个单位模$4$都同余于$1$或$-1$，所以它恰好以一种方式等于$\pm 1$乘上$1 + 4\mathbb{Z}_2$中的一个元素。
:::

@fig:lcdv-units画出了$p = 5$的三个部分：一个整数、一个单位根和一个$5$进整数。

::: figure fig:lcdv-units {fig=t5-lcdv-units width=0.95}
$\mathbb{Q}_5^\times$的三个部分。元素$5^m\zeta(1 + 5)^a$的估值$m \in \mathbb{Z}$、单位根$\zeta \in \{[1], [2], [3], [4]\}$和指数$a \in \mathbb{Z}_5$，用剩余类的树来表示。标出的路径属于$7 = [2] \cdot 6^a$，其中$a \equiv 20 \pmod{25}$。
:::

::: example ex:lcdv-unit-seven (7在$\mathbb{Q}_5^\times$中的坐标)
写$7 = [2] \cdot 6^a$，如图@fig:lcdv-units所示。模$25$有$[2] \equiv 7$，所以$6^a \equiv 1 \pmod{25}$，且$5$整除$a$。模$125$有$[2] \equiv 57$和$7 \cdot 57^{-1} \equiv 101$。由于$6^5 \equiv 26$和$6^{20} \equiv 26^4 \equiv 101 \pmod{125}$，得到$a \equiv 20 \pmod{25}$。对数给出同样结果，无须搜索：$a = \log(7/[2])/\log 6$，这就是$\frac{\log(7^4)}{4\log 6}$。
:::

## 特征为 p

::: theorem thm:lcdv-units-p (特征为$p$的单位) {lean="none: the proof is long and is left to a later pass"}
设 $K = \mathbb{F}_q((t))$与 $q = p^f$，设 $w_1, \dots, w_f$是 $\mathbb{F}_q$关于 $\mathbb{F}_p$的一个基。设 $I$为满足 $(n, i)$的数对集合，其中 $n \geq 1$与 $p$互素且 $1 \leq i \leq f$。该映射
$$ \prod_{(n, i) \in I} \mathbb{Z}_p \to U_K^{(1)} , \qquad (a_{n, i}) \mapsto \prod_{(n, i) \in I} (1 + w_it^n)^{a_{n, i}} , $$ {#eq:lcdv-units-p}
是拓扑群同构，也是$\mathbb{Z}_p$-模同构。因此$U_K^{(1)}$是可数多个$\mathbb{Z}_p$的乘积。
:::

::: proof
**地图。** 因子$(n, i)$位于$U_K^{(n)}$中，且仅有有限多对满足$n$低于某个上界。因此，该乘积无论以何种顺序收敛。它是一个同态，由@eq:lcdv-power-rules得出。它是连续的：模$t^N$时，仅有限多个$a_{n, i}$满足$n < N$，且对每个情况仅有限个数字起作用。

**各层。** 将$a_{n, i} = \sum_{s \geq 0} c_{n, i, s}p^s$按数字$c_{n, i, s} \in \{0, \dots, p - 1\}$展开。在特征$p$下，
$$ (1 + w_it^n)^{p^s} = 1 + w_i^{p^s}t^{np^s} . $$
每个整数$m \geq 1$都可以唯一写成$np^s$，其中$s \geq 0$，且$n$与$p$互素。因此$(a_{n, i})$的像是所有$m = np^s \geq 1$对应的这些元素的乘积，即
$$ g_m = \prod_{i = 1}^f \bigl( 1 + w_i^{p^s}t^m \bigr)^{c_{n, i, s}} \in U_K^{(m)} . $$ {#eq:lcdv-level-factor}
$g_m$在$U_K^{(m)}/U_K^{(m + 1)} \cong \mathbb{F}_q$中的类是$\sum_i c_{n, i, s}w_i^{p^s}$。映射$w \mapsto w^{p^s}$是$\mathbb{F}_q$在$\mathbb{F}_p$上的自同构，因此$w_i^{p^s}$也是基。所以对每个$m$，$f$位的$p^f$种选法恰好给出每个类一次。

**双射。** 设$u \in U_K^{(1)}$。对$m = 1$，有唯一一组数字满足$ug_1^{-1} \in U_K^{(2)}$；再对$m = 2$，有唯一一组数字满足$u(g_1g_2)^{-1} \in U_K^{(3)}$；依此类推。所有$g_m$的乘积为$u$。若两组数据有相同的像，同样的论证逐层说明它们的数字相同。从紧空间到豪斯多夫空间的连续双射是同胚。
:::

::: example ex:lcdv-units-f2 (特征为2时的第一个因式)
这里$f = 1$，生成元是$1 + t, 1 + t^3, 1 + t^5, \ldots$。取$u = 1 + t + t^2$。我们有$u/(1 + t) = 1 + t^2/(1 + t) = 1 + t^2 + t^3 + \cdots$。$m = 2 = 1 \cdot 2$对应的因子是$(1 + t)^2 = 1 + t^2$。下一步求因子$1 + t^3$。事实上$u(1 + t) = 1 + t^3$，所以$u = (1 + t)^{-1}(1 + t^3)$，且在$\mathbb{Z}_2$中$-1 = 1 + 2 + 4 + \cdots$。
:::

两个定理描述了不同的群。在特征$0$时，$\mathbb{Z}_p$-模$U_K^{(1)}$是有限生成的，并可能有挠部分。在特征$p$时，它需要无限多个生成元且没有挠部分。在特征$p$中，对数@eq:lcdv-log不存在，因为含有$p \mid n$的项分母为$0$。

::: check chk:lcdv-units
1. 哪些$a \in \mathbb{Z}_2$满足$5^a \equiv 1 \pmod{64}$？
2. 在同构意义下，$K^\times$对$K = \mathbb{Q}_3(\sqrt{-3})$等于什么？使用@ex:lcdv-roots-of-order-p，以及该域没有阶为$9$的元素。
3. 将$1 + t^2 + t^3 \in \mathbb{F}_2((t))$表示为生成元的乘积，模$t^4$。
:::
