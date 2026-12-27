---
title: 分圆域的群
---

设$p$为素数，$\zeta$为阶$p^n$的单位根，且$n \geq 1$。设$L = \mathbb{Q}_p(\zeta)$。由@thm:lunr-cyclotomic可知，扩张$L/\mathbb{Q}_p$是全分歧的，$\mathcal{O}_L = \mathbb{Z}_p[\zeta]$，且$G = (\mathbb{Z}/p^n)^\times$。对$0 \leq m \leq n$，令
$$ G(m) = \{a \in (\mathbb{Z}/p^n)^\times : a \equiv 1 \pmod{p^m}\} . $$ {#eq:lrmg-congruence-group}
所以$G(0) = G$和$G(n) = 1$。对于$m > n$我们也写出$G(m) = 1$。

::: proposition prop:lrmg-cyclotomic (分圆域的分歧群) {lean="none: Mathlib has no p-adic cyclotomic fields"}
1. 设$a \not\equiv 1 \pmod{p^n}$，并设$p^m$为整除$a - 1$的$p$的最高次幂。则$i_G(\sigma_a) = p^m$。
2. 当$-1 \leq u \leq 0$时，有$G_u = G$。当$1 \leq m \leq n$且$p^{m - 1} - 1 < u \leq p^m - 1$时，有$G_u = G(m)$。
3. $\varphi_{L/\mathbb{Q}_p}(p^m - 1) = m$对于$0 \leq m \leq n$。
4. 对于$v \geq 0$，有$G^v = G(\lceil v \rceil)$，其中$\lceil v \rceil$是满足$\geq v$的最小整数。
:::

::: proof
*第一部分.* 由@prop:lrmg-lower$i_G(\sigma_a) = v_L(\zeta^a - \zeta) = v_L(\zeta^{a - 1} - 1)$可知，数$\zeta' = \zeta^{a - 1}$是阶为$p^{n - m}$的单位根，且$n - m \geq 1$。因此$\zeta' - 1$是$\mathbb{Q}_p(\zeta')$的一个一致化元。其赋值$v_L$正是$L/\mathbb{Q}_p(\zeta')$的分歧指数，即
$$ \frac{\varphi(p^n)}{\varphi(p^{n - m})} = \frac{p^{n - 1}(p - 1)}{p^{n - m - 1}(p - 1)} = p^m . $$

*第二部分.* $\sigma_a \in G_u$表示$p^m \geq u + 1$，或$a = 1$。若$p^{m' - 1} < u + 1 \leq p^{m'}$，则这说明$m \geq m'$，故$a \in G(m')$。

*第三部分.* 从$p^{j - 1} - 1$到$p^j - 1$的区间长度为$\varphi(p^j)$。在该区间上$\varphi_{L/\mathbb{Q}_p}$的斜率为$\frac{\lvert G(j) \rvert}{\lvert G \rvert} = \frac1{\varphi(p^j)}$。因此函数在此区间上增长了$1$。对$j = 1, \dots, m$逐项相加。

*第四部分。* 对于$v = 0$，我们有$G^0 = G_0 = G = G(0)$。对于$m - 1 < v \leq m$，当$1 \leq m \leq n$时，由第3部分得$p^{m - 1} - 1 < \psi(v) \leq p^m - 1$。因此$G^v = G(m)$由第2部分得出。对于$v > n$，我们有$G^v \subseteq G^n = 1$。
:::

下断点按$p$的幂增长。当$p$为奇数时，它们是$p^m - 1$，其中$0 \leq m < n$；上断点为$0, 1, \dots, n - 1$。当$p = 2$时，有$G(1) = G$，因此缺少了前几项：下断点为$1, 3, 7, \dots, 2^{n - 1} - 1$，上断点为$1, 2, \dots, n - 1$。@fig:lrmg-cyclotomic展示了$p^n = 27$的情况。

::: figure fig:lrmg-cyclotomic {fig=t5-lrmg-cyclotomic width=0.95}
群$(\mathbb{Z}/27)^\times$有$18$个元素$a$。内部的集合是$G(1)$，有$9$个元素，以及$G(2) = \{1, 10, 19\}$。图中的标签给出数值$u \geq 0$和$v \geq 0$，其中$G_u$和$G^v$等于该集合。所有上断点$0, 1, 2$都是整数。下断点为$0, 2, 8$。
:::

上断点不依赖于$n$。因此它们可以取极限。

::: example ex:lrmg-infinite-tower (所有阶为$p$的幂的单位根)
设$\Omega$是所有$\mathbb{Q}_p(\zeta_{p^n})$的并集。映射$\sigma$对$\Omega$的每个$n$都有一个数$a_n \in (\mathbb{Z}/p^n)^\times$，满足$a_{n + 1} \equiv a_n \pmod{p^n}$。因此$\operatorname{Gal}(\Omega/\mathbb{Q}_p)$是逆极限$\mathbb{Z}_p^\times$。由@cor:lrmg-infinite及命题的第4部分可知。
$$ \operatorname{Gal}(\Omega/\mathbb{Q}_p)^v = 1 + p^{\lceil v \rceil}\mathbb{Z}_p \quad (v > 0) , $$ {#eq:lrmg-tower-groups}
且该群为$\mathbb{Z}_p^\times$，对应$v = 0$。断点为数$0, 1, 2, \dots$，若$p = 2$则不包含$0$。上编号即第4章中单位$U_{\mathbb{Q}_p}^{(m)}$的滤过。上号逐层计数，而同一群的下号为$p^m - 1$。
:::

在这个例子中，伽罗瓦群就是单位群，且两条链一致。类域论对每个局部域$K$证明了这一点：单位$U_K$是$K$的最大阿贝尔扩张的惯性群，而$U_K^{(m)}$对应上号为$m$的群。这是T6的主题。下一节证明第一个片段。

::: check chk:lrmg-cyclotomic
1. 给出$\mathbb{Q}_5(\zeta_{25})$的下断点和上断点。
2. 对$\mathbb{Q}_2(\zeta_{2^n})$且$n \geq 2$，求$i_G(\sigma_{-1})$。若$n = 3$，商群模$\{1, \sigma_{-1}\}$的上断点是几？
3. 对于$\mathbb{Q}_3(\zeta_{81})$，$G^{5/2}$是哪个群？给出它的阶。
:::
