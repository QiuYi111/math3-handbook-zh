---
title: 答案与解法
---

## 自我检测

::: answer chk:dede-opening
1. 数$\sqrt{-5}$不在$P$、$Q$、$Q'$中的任何一个里，所以它的列是$(0, 0, 0)$。对于$1 + 2\sqrt{-5}$，同余式表明它在$Q'$中，而不在$P$或$Q$中。另外$(1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) = 21 = 3 \cdot 7$。$21$在$Q'$处的指数是$1$，因为$7$是$A_{Q'}$中的单位。所以该列是$(0, 0, 1)$。
2. $PQQ' = 3P$。它不是主理想：如果$3P = (\alpha)$，那么$P = (\alpha/3)$将是主理想。
3. 在$A_Q$中，数$2$和$1 - \sqrt{-5}$都是单位，因为它们都不在$Q$中。因此$3 = (1 + \sqrt{-5})(1 - \sqrt{-5})/2$是$1 + \sqrt{-5}$的倍数，$Q$的第二个生成元就够了。
:::

::: answer chk:dede-valuation
1. $v(y/x) = (-1, 1) < 0$，所以$y/x \notin V$。$v(x/y) = (1, -1) > 0$，所以$x/y$是元素，但不是单位。$v(x + y) = (0, 1)$，所以$(x + y)/y$的值为$0$，且它是单位。
2. $v_2(12/5) = 2$，$v_2(3/4) = -2$。两个值不同，所以和的值为$-2$。实际上，这个和是$63/20$。
3. 不对，它既不包含$2/3$也不包含$3/2$。
:::

::: answer chk:dede-dvr
1. 除$18$外都成立。它们的值依次为$1$、$1$、$2$、$1$和$1$。
2. $x^2 + x^5 = x^2(1 + x^3)$的值是$2$，$x^3$的值是$3$，所以$n = 2$。
3. 理想$(\pi)^n$包含$\pi^n$，后者在域中不是$0$。
:::

::: answer chk:dede-dedekind
1. $\mathbb{Q}$是一个域，$\mathbb{Z}[1/6]$是主理想整环，所以两者都是戴德金整环。$\mathbb{Z}[\sqrt 6]$是戴德金整环，因为$6 \equiv 2 \pmod 4$。$\mathbb{Z}[\sqrt 5]$不是整闭的，因为$5 \equiv 1 \pmod 4$。$\mathbb{Z}[x]$有素理想链$0 \subset (2) \subset (2, x)$，所以它的维数至少是$2$。
2. $10 = 2 \cdot 5$和$5 = -(\sqrt{-5})^2$。在$P$处，数$5$是单位，且$v_P(2) = 2$，所以$v_P(10) = 2$。在$(\sqrt{-5})$处，数$2$是单位，且$5$的值为$2$，所以值又是$2$。
3. 它是一个整环，由@prop:lclz-noetherian知它是诺特环，由@prop:intx-normal-local知它是整闭的。它的素理想与$A$的素理想一一对应，包含关系也相同，所以它的维数至多为$1$。它可以是域。
:::

::: answer chk:dede-fractional
1. 由$QQ' = (3)$得$Q^{-1} = \tfrac13 Q'$。
2. $\tfrac{12}{5}\mathbb{Z} = (2)^2(3)(5)^{-1}$.
3. 如果$\beta x$和$\beta y$都是多项式，就把$\beta = f/g$写成最简分数形式。那么$g$同时整除$x$和$y$，所以$g$是常数。于是$I^{-1} = k[x, y]$，且$II^{-1} = I \ne k[x, y]$。所以$I$不可逆。
:::

::: answer chk:dede-class-group
1. $PQ = (1 + \sqrt{-5})$是主理想。$PQQ' = 3P$不是。在类群中，$P$所在类的三个因子相乘，得到$P$所在的类。
2. $Q$所在类的阶是$2$，所以$Q^2$是主理想，它的范数是$9$。数$2 - \sqrt{-5}$的范数是$9$，它属于$Q$，因为$2 \equiv -1 \pmod 3$。它不属于$Q'$，因为$2 \not\equiv 1 \pmod 3$。因此，$(2 - \sqrt{-5})$是范数整除$9$的素理想之积，不被$Q'$整除，并且等于$Q^2$。
3. 格$\mathbb{Z}[i]$的面积是$1$，所以$N(J) \le 2/\sqrt 3 < 2$。因此在每个类中都有$J = \mathbb{Z}[i]$，类群是平凡的。
:::

::: answer chk:dede-modules
1. 不对。它同构于$R^2 \oplus PQQ'$，而$PQQ' = 3P$不是主理想。
2. 两个，即$R^5$和$R^4 \oplus P$，每个类各一个。
3. 由定理第3部分，取$n = m = 2$，得$J' = \lambda J$，其中$\lambda \in K$非零。乘以$\lambda$是$J \to J'$上的同构。
:::

## 练习题

::: solution exr:dede-p-squared
$P^2$由$4$、$2(1 + \sqrt{-5})$和$(1 + \sqrt{-5})^2 = 2(-2 + \sqrt{-5})$生成。这三个向量都在$(2)$中。后两个向量的差是$6$，且$6 - 4 = 2$，所以$2 \in P^2$。因此$P^2 = (2)$。乘以$\tfrac12$得$P \cdot \tfrac12 P = A$，所以$P^{-1} = \tfrac12 P$。它由$1$和$\tfrac12(1 + \sqrt{-5})$生成。
:::

::: solution exr:dede-z-p
设$\alpha = p^na/b$，$\beta = p^mc/d$，且$p$不整除$a, b, c, d$中的任何一个。由唯一分解，$n$只依赖于$\alpha$。有$\alpha\beta = p^{n + m}ac/(bd)$，且$p \nmid ac$，所以$p \nmid bd$，因此$v_p(\alpha\beta) = n + m$。若$n \le m$且$\alpha + \beta \ne 0$，则$\alpha + \beta = p^n(ad + p^{m - n}bc)/(bd)$。括号内的分子是整数，所以值至少为$n$。值群是$\mathbb{Z}$，因为$v_p(p) = 1$。

最简分数的$v_p \ge 0$成立，当且仅当$p$不整除它的分母。因此$v_p$环是$\mathbb{Z}_{(p)}$，而$p$是一致化元，因为$v_p(p) = 1$。由@lem:dede-powers知，对$n \ge 0$，理想是$0$和$(p^n)$。
:::

::: solution exr:dede-power-series
设$f = \sum a_nx^n$，其中$a_0 \ne 0$。我们找$g = \sum b_nx^n$满足$fg = 1$。这是说，对$n \ge 1$，$a_0b_0 = 1$且$a_0b_n = -(a_1b_{n-1} + \dots + a_nb_0)$。由于$a_0$在$k$中可逆，这些方程逐个确定$b_0, b_1, \dots$。

非零级数可写成$x^nu$，其中$n$是系数非零的最小指数，且$u(0) \ne 0$。两个这样的级数之商形如$x^{n - m}u/w$，且$u/w$是单位。对$n \in \mathbb{Z}$，令$v(x^nu) = n$。则$v$是可加的。若$n \le m$，则只要$x^nu + x^mw = x^n(u + x^{m - n}w)$不为$0$，它的值至少为$n$。所以$v$是一个离散赋值。它的赋值环由$0$和满足$n \ge 0$的$x^nu$组成，这就是$k[[x]]$。
:::

::: solution exr:dede-which
- $\mathbb{Q}$是它自身的赋值环，也是戴德金整环。它不是离散赋值环，因为离散赋值环不是域。
- $\mathbb{Z}_{(5)}$具有这三个性质。
- $\mathbb{Z}[1/5]$是主理想整环，所以是戴德金整环。它既不含$2/3$，也不含$3/2$，所以不是赋值环，也不是离散赋值环。
- $\mathbb{Z}[\sqrt{-3}]$不是整闭的，因为$-3 \equiv 1 \pmod 4$。所以它不具备这些性质中的任何一条。
- $k[x, y]$既不含$x/y$，也不含$y/x$，所以不是赋值环，也不是离散赋值环。它的维数至少为$2$，所以不是戴德金整环。
- @ex:dede-lex的环是赋值环。它不是诺特环，所以既不是离散赋值环，也不是戴德金整环。
:::

::: solution exr:dede-intersection
由于$0$是整数，$\alpha \ne 0$。

1. 假设$\alpha^{-1}$是$A[\alpha^{-1}]$的单位。则$\alpha \in A[\alpha^{-1}]$，所以$\alpha = c_0 + c_1\alpha^{-1} + \dots + c_n\alpha^{-n}$，其中$c_i \in A$。乘以$\alpha^n$得$\alpha^{n + 1} - c_0\alpha^n - \dots - c_n = 0$，所以$\alpha$在$A$上整，矛盾。
2. 由第1部分，存在$B = A[\alpha^{-1}]$的极大理想$\mathfrak{n}$包含$\alpha^{-1}$。对局部环$B_{\mathfrak{n}} \subseteq K$应用@thm:dede-existence。赋值环$V$包含$A$，它的极大理想包含$\alpha^{-1}$。若$\alpha$在$V$中，则$\alpha^{-1}$是$V$的单位，这与事实不符。
:::

::: solution exr:dede-lex
1. 值群包含$v(x) = (1, 0)$和$v(y) = (0, 1)$，它们生成$\mathbb{Z}^2$。设$h = f/g$的值为$0$。则$f$和$g$的最低次项指数相同，系数分别是$c$和$c'$。在$c'f - cg$中这些项抵消，所以$h - c/c' = (c'f - cg)/(c'g)$是$0$，或具有正的值。$V$中值为正的元素属于$(y)$。所以$V$的每个元素都模$(y)$同余于$k$中的某个元素，且$k \cap (y) = 0$。
2. 设$f$是非零多项式，且$v(f) = (i, j)$。则$f = x^if_1$，其中$f_1$是多项式，$f_1(0, y) = \sum_l c_{il}y^l$在$y = 0$处的阶为$j$。特别地，$f_1$是$W$的单位。因此，对每个满足$v(h) = (i, j)$的$h \ne 0$∈$k(x, y)$，有$x^iu$，其中$u \in W^\times$，且$u(0, y)$的阶为$j$。若$i < 0$，则$h \notin W$且$h \notin V$。若$i > 0$，则$h \in V$，且$h \in W$，并有$h(0, y) = 0$。若$i = 0$，则$h \in W$，且$h(0, y)$的阶为$j$。它属于$k[y]_{(y)}$当且仅当$j \ge 0$，这正是$h \in V$的条件。
3. 由第2部分，$xW$是环映射$V \to k[y]_{(y)}$，$h \mapsto h(0, y)$的核。所以它是$V$的一个素理想，即本例的$\mathfrak{p}$。$V$中不属于$\mathfrak{p}$的元素，其值为$(0, j)$，所以它是$W$的单位。因此$V_{\mathfrak{p}} \subseteq W$。反之，设$h \in W$非零，值为$(i, j)$，且$i \ge 0$。当$n$足够大时，$y^nh$的值$(i, j + n)$至少为$0$。所以$y^nh \in V$，且由$y \notin \mathfrak{p}$得$h \in V_{\mathfrak{p}}$。
:::

::: solution exr:dede-three-splits
1. 理想 $QQ'$ 由 $9$、$3(1 - \sqrt{-5})$、$3(1 + \sqrt{-5})$ 和 $6$ 生成，因此 $QQ' \subseteq (3)$。根据 @lem:dede-norm，二者范数均为 $9$，所以它们相等。其次，$1 + \sqrt{-5}$ 属于 $P \cap Q$，而由 $P$ 和 $Q$ 互素可知 $PQ$ 即为该处所指，因此 $(1 + \sqrt{-5}) \subseteq PQ$，且二者范数均为 $6$。对于 $PQ'$，以同样方式使用 $1 - \sqrt{-5} \in P \cap Q'$。
2. 同$3^2 \equiv -5 \pmod 7$，@prop:dede-quadratic-primes给出$(7) = SS'$，其中$S = (7, \sqrt{-5} - 3)$，$S' = (7, \sqrt{-5} + 3)$。所以$(21) = QQ'SS'$，其中四个不同的素理想的范数是$3, 3, 7, 7$。它们都不是主理想，因为$a^2 + 5b^2$从不等于$3$或$7$。由@prop:dede-class-z-sqrt-5，其中任意两个的乘积是主理想。所以$21$的一个不可约因子的生成元恰好是其中两个素理想的乘积。共有三种配对方式：
$$ QQ' \cdot SS', \qquad QS \cdot Q'S', \qquad QS' \cdot Q'S . $$
第一个是$3 \cdot 7$。数$4 + \sqrt{-5}$属于$Q$，因为$4 \equiv 1 \pmod 3$。它属于$S$，因为$4 + 3 = 7$。它的范数是$21$，所以$QS = (4 + \sqrt{-5})$。数$1 + 2\sqrt{-5}$属于$Q'$和$S$，因为$1 + 2 \cdot 3 = 7$，且它的范数是$21$。所以$Q'S = (1 + 2\sqrt{-5})$。不计顺序和单位，因式分解为
$$ 21 = 3 \cdot 7 = (4 + \sqrt{-5})(4 - \sqrt{-5}) = (1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) . $$
:::

::: solution exr:dede-two-generators
1. 包含$\mathfrak{p}^n$的素理想包含$\mathfrak{p}$，所以它等于$\mathfrak{p}$。因此$A/\mathfrak{p}^n$是局部环，不在$\mathfrak{p}/\mathfrak{p}^n$中的元素都是单位。所以对$\mathfrak{p}$局部化不改变它，且$A/\mathfrak{p}^n \cong A_{\mathfrak{p}}/\mathfrak{p}^nA_{\mathfrak{p}}$。它是离散赋值环的商环，其中每个理想都是主理想。
2. 若$I = A$，商为$0$。否则$I = \mathfrak{p}_1^{n_1} \cdots \mathfrak{p}_r^{n_r}$，其中各素理想两两不同，且由中国剩余定理得$A/I \cong \prod_i A/\mathfrak{p}_i^{n_i}$。有限个环的乘积的理想是各理想之积。由第1部分，这些理想有生成元$c_i$，而$(c_1, \dots, c_r)$生成该乘积。
3. 设$\alpha \in I$非零。对理想$\alpha A$用第2部分，$A/\alpha A$的理想$I/\alpha A$由某个$\beta \in I$的类生成。所以$I = \alpha A + \beta A$。
:::

::: solution exr:dede-semilocal
设$\mathfrak{p}_1, \dots, \mathfrak{p}_r$是全部非零素理想，$I$是非零理想。由@prop:dede-crt的第2部分，存在非零的$\alpha \in I$，使得对所有$i$都有$v_{\mathfrak{p}_i}(\alpha) = v_{\mathfrak{p}_i}(I)$。由@thm:dede-factorization，$\alpha A$和$I$相等，因为它们的指数相同。证明也适用于域：此时$r = 0$，$I = A$，而$\alpha$是任意非零元素。
:::

::: solution exr:dede-hyperelliptic
1. 设$g$是$f$的一个不可约因式。由于$g^2 \nmid f$，$f$在$k(x)$中不是平方数。因此$y^2 - f$在$k(x)$上不可约，且$L = k(x)(\sqrt f)$的次数为$2$。它可分离，因为特征不是$2$。环$B$在$k[x]$上是自由的，基为$1, y$，所以$y \mapsto \sqrt f$将$B$同构于$k[x] + k[x]\sqrt f \subset L$。元素$\sqrt f$在$k[x]$上是整数，因此$B$中的所有元素都是整数。

   反之，设$\alpha = a + b\sqrt f$是整元，且$a, b \in k(x)$。若$b = 0$，则$a \in k[x]$，因为$k[x]$是整闭的。若$b \ne 0$，则$\alpha$的最小多项式是$T^2 - 2aT + (a^2 - fb^2)$，由@lem:intx-minpoly，其系数属于$k[x]$。所以$a \in k[x]$，因为$2$可逆，且$fb^2 \in k[x]$。若不可约的$g$整除$b$的约分后的分母，则$g^2$整除$f$。这是不可能的，所以$b \in k[x]$。因此$B$是整闭包，且由@prop:dede-closure知它是戴德金整环。
2. 多项式$x + 1$在$k(x)$中不是平方。所以$y^2 - x^2(x + 1)$在$k(x)$上不可约。如上所述，该环通过$y \mapsto x\sqrt{x + 1}$嵌入域$k(x)(\sqrt{x + 1})$。所以它是整环。元素$t = y/x$满足$t^2 = x + 1$，所以它在该环上整。它不在该环中，因为该环的元素是$a + by$，其中$a, b \in k[x]$，而$1/x \notin k[x]$。所以该环不是整闭的。
:::

::: solution exr:dede-dvr
1. *1 推出 6* 由定义。*6 推出 3*：$\mathfrak{m}$是有限生成的，所以由@prop:dede-valuation-local知它是主理想。*3 推出 5*：若$\mathfrak{m} = (\pi)$，则$\pi$的等价类生成$\mathfrak{m}/\mathfrak{m}^2$，所以维数至多为$1$。它不是$0$，因为若$\mathfrak{m} = \mathfrak{m}^2$，则由中山引理可得$\mathfrak{m} = 0$。*5 推出 3*：设$\pi$的等价类生成$\mathfrak{m}/\mathfrak{m}^2$。则$(\pi) + \mathfrak{m}^2 = \mathfrak{m}$，所以由中山引理（A6，@thm:jrad-nakayama）得$(\pi) = \mathfrak{m}$。结合@thm:dede-dvr，六个条件等价。
2. 取定理证明中的$a$和$b$，并满足$b \notin (a)$和$b\mathfrak{m} \subseteq (a)$。则$b/a \in \mathfrak{m}^{-1}$和$b/a \notin A$，所以$\mathfrak{m}^{-1} \ne A$。设$A$是整闭的。因为$1 \in \mathfrak{m}^{-1}$，有$\mathfrak{m} \subseteq \mathfrak{m}\mathfrak{m}^{-1} \subseteq A$，所以$\mathfrak{m}\mathfrak{m}^{-1}$是$\mathfrak{m}$或$A$。在第一种情形下，每个$\beta \in \mathfrak{m}^{-1}$都把忠实有限生成模$\mathfrak{m}$映入自身。于是$\beta$在$A$上整，所以$\beta \in A$。由此得$\mathfrak{m}^{-1} = A$，这是错误的。所以$\mathfrak{m}\mathfrak{m}^{-1} = A$。

   设$I$是局部整环的一个可逆理想。则$\alpha_1\beta_1 + \dots + \alpha_n\beta_n = 1$，其中$\alpha_i \in I$且$\beta_i \in I^{-1}$。非单位构成一个理想，所以某个$u = \alpha_i\beta_i$是单位。对$\alpha \in I$，有$\alpha = u^{-1}(\alpha\beta_i)\alpha_i \in (\alpha_i)$。所以$I = (\alpha_i)$。
:::

::: solution exr:dede-factorization
若$A$是域，则$I = A$，且空积是唯一的乘积。设$A$不是域。

1. 若$I = A$，则没有素理想包含$I$。否则$I$有极小准素分解（@prop:pdec-minimal-exists），所以只有有限多个素理想在$I$上极小（@prop:pdec-isolated-minimal）。由@prop:prsp-minimal-exist，包含$I$的素理想必包含其中一个。在$I$上的素理想都不是零理想，所以都是极大理想，且每一个都等于某个极小素理想。
2. 指数存在，是因为$A_{\mathfrak{p}}$是离散赋值环（DVR）。若$I \not\subseteq \mathfrak{p}$，则$IA_{\mathfrak{p}} = A_{\mathfrak{p}}$且$n_{\mathfrak{p}} = 0$。所以乘积$J = \prod_{\mathfrak{p}} \mathfrak{p}^{n_{\mathfrak{p}}}$是有限的。设$\mathfrak{m}$是极大理想。对$\mathfrak{p} \ne \mathfrak{m}$，有$\mathfrak{p} \not\subseteq \mathfrak{m}$，所以$\mathfrak{p}A_{\mathfrak{m}} = A_{\mathfrak{m}}$。因此$JA_{\mathfrak{m}} = \mathfrak{m}^{n_{\mathfrak{m}}}A_{\mathfrak{m}} = IA_{\mathfrak{m}}$。于是模$(I + J)/I$和$(I + J)/J$在每个极大理想处都是$0$。由@prop:lclz-exact-local可知，它们是$0$，且$I = I + J = J$。
3. 若$I = \prod_{\mathfrak{p}} \mathfrak{p}^{m_{\mathfrak{p}}}$，同样的计算得$IA_{\mathfrak{p}} = \mathfrak{p}^{m_{\mathfrak{p}}}A_{\mathfrak{p}}$。由@lem:dede-powers，离散赋值环的极大理想的不同幂互不相同，所以$m_{\mathfrak{p}} = n_{\mathfrak{p}}$。
:::

::: solution exr:dede-class-group
1. 从$\alpha$中减去$A$的一个元素，可以假定$\alpha = a + b\sqrt{-5}$且$|a|, |b| \le \tfrac12$。若$|b| \le \tfrac38$，取$t = 1$和$\gamma = 0$，因为$N(\alpha) \le \tfrac14 + 5 \cdot \tfrac{9}{64} = \tfrac{61}{64}$。否则$\tfrac34 < |2b| \le 1$。取$t = 2$。从$2\alpha$中减去$\pm\sqrt{-5}$和一个整数，得到$a' + b'\sqrt{-5}$，其中$|a'| \le \tfrac12$，且$|b'| \le \tfrac14$，范数至多为$\tfrac14 + \tfrac{5}{16} = \tfrac{9}{16}$。若开始时从$\alpha$中减去了$\varepsilon \in A$，就把$t\varepsilon$加到$\gamma$上。
2. 设$\delta \in I$。对$\alpha = \delta/\beta$选取$t$和$\gamma$。则$t\delta - \gamma\beta$属于$I$，且其范数小于$N(\beta)$。所以它是$0$，且$t\delta \in \beta A$。因为$t$整除$2$，故$2\delta \in \beta A$。
3. 由第2部分，$J = 2\beta^{-1}I$是$A$的理想。它属于$I$类，且包含$2\beta^{-1}\beta = 2$。所以$J$整除$(2) = P^2$，而$J$是$A$、$P$或$(2)$。因此每一类都是$[A]$或$[P]$。理想$P$不是主理想，因为其范数都不为$2$。所以阶为$2$。
:::

::: solution exr:dede-sum
1. 对$x \in I$和$y \in J$，$bx$和$ay$都在$IJ$中，所以映射映入$R \oplus IJ$。映射$(u, w) \mapsto (au + w, bu - w)$从$R \oplus IJ$到$I \oplus J$。这两个映射互为逆映射：$a(x + y) + bx - ay = (a + b)x = x$和$b(x + y) - bx + ay = y$，以及$(au + w) + (bu - w) = u$和$b(au + w) - a(bu - w) = w$。对$P$和$Q$，取$a = -2$和$b = 3$。该映射是$(x, y) \mapsto (x + y, 3x + 2y)$，从$P \oplus Q$到$R \oplus (1 + \sqrt{-5})$。
2. 设$I$和$J$是非零分式理想。如同@prop:dede-sum的证明，把$J$换成$R$内的倍数，并把$I$换成与$J$互素的倍数$\lambda I \subseteq R$。则第1部分适用，且$I \oplus J \cong R \oplus \lambda IJ \cong R \oplus IJ$。有限生成的无挠模$M \ne 0$由@prop:dede-torsion-free同构于$I_1 \oplus \dots \oplus I_n$，应用$n - 1$次得$R^{n-1} \oplus I_1 \cdots I_n$。
3. 秩相加，所以$M$和$M'$有相同的秩$n$。若$n = 0$，两者都是$0$；若$N = 0$，则无需证明。否则$M \cong R^{n-1} \oplus J$，$M' \cong R^{n-1} \oplus J'$且$N \cong R^{m-1} \oplus C$。由第2部分，$M \oplus N \cong R^{n + m - 1} \oplus JC$且$M' \oplus N \cong R^{n + m - 1} \oplus J'C$。由@thm:dede-steinitz的第3部分，存在非零的$\lambda \in K$使$J'C = \lambda JC$。乘以$C^{-1}$得$J' = \lambda J$，所以$M \cong M'$。
:::

::: solution exr:dede-kummer
1. $\zeta$的极小多项式是$\Phi_{23} = 1 + x + \dots + x^{22}$，所以$A \cong \mathbb{Z}[x]/(\Phi_{23})$。有$\Phi_{23}(2) = 2^{23} - 1 = 47 \cdot 178481$。因此$\zeta \mapsto 2$定义了从$A$到$\mathbb{F}_{47}$的满射，且$A/\mathfrak{q} \cong \mathbb{F}_{47}$。
2. 设$F = \mathbb{Q}(\sqrt{-23})$，令$H$是$\mathbb{Q}(\zeta)$的保持$F$不变的自同构群。对$\alpha \in A$，令$\beta = \prod_{\sigma \in H} \sigma(\alpha)$。每个$\sigma(\alpha)$都属于$A$，所以$\beta$在$\mathbb{Z}$上整，且$\beta$被$H$固定，所以$\beta \in F$。由于$-23 \equiv 1 \pmod 4$，由@prop:intx-quadratic得$\beta = (a + b\sqrt{-23})/2$，其中$a, b \in \mathbb{Z}$。$\alpha$的范数是它所有共轭的乘积。这些共轭落在$H$的两个陪集中，所以范数为$\beta\bar\beta = (a^2 + 23b^2)/4$。
3. 假设$\mathfrak{q} = (\alpha)$。环$A$是$\mathbb{Z}$上的自由模，基为$1, \zeta, \dots, \zeta^{21}$。$\alpha A$的指数等于乘以$\alpha$的行列式的绝对值，也就是$\alpha$的范数。所以$a^2 + 23b^2 = 4 \cdot 47 = 188$。于是$|b| \le 2$，而$a^2$是$188$、$165$或$96$。这些都不是平方数。所以$\mathfrak{q}$不是主理想。
:::

::: solution exr:dede-pruefer
1. 设$A$是 Prüfer 整环，$\mathfrak{p}$是素理想。设$a, b \in A$非零，且$I = (a, b)$。因为$II^{-1} = A$，存在$\beta, \gamma \in I^{-1}$，使$a\beta + b\gamma = 1$。$a\beta$、$b\beta$、$a\gamma$、$b\gamma$都在$A$中。$a\beta$和$b\gamma$中有一个不在$\mathfrak{p}$中。若它是$a\beta$，则$b/a = (b\beta)/(a\beta) \in A_{\mathfrak{p}}$。否则$a/b = (a\gamma)/(b\gamma) \in A_{\mathfrak{p}}$。所以$A_{\mathfrak{p}}$是赋值环。

   反之，设所有$A_{\mathfrak{p}}$都是赋值环，且$I$由非零元$\alpha_1, \dots, \alpha_n$生成。假设$II^{-1}$含于极大理想$\mathfrak{m}$。令$v$是$A_{\mathfrak{m}}$的赋值，并把生成元排序，使$v(\alpha_1)$最小。则$\alpha_i/\alpha_1 = a_i/s$，其中$a_i \in A$且$s \in A \setminus \mathfrak{m}$。所以$s/\alpha_1 \in I^{-1}$且$s \in II^{-1} \subseteq \mathfrak{m}$，矛盾。
2. 在诺特整环中，每个理想都是有限生成的，每个非零分式理想都是$\alpha I$与$\alpha \in K^\times$的乘积，其中$I$是非零理想。所以该整环是 Prüfer 整环，当且仅当每个非零分式理想都可逆，而这由@thm:dede-invertible给出。在@ex:dede-lex的环中，每个有限生成理想都是主理想，所以每个非零理想都可逆。该环是 Prüfer 整环，但不是诺特环。
:::

::: solution exr:dede-compute
由@prop:dede-quadratic-primes，存在范数为$p$的素理想，当且仅当$-5$是模$p$的平方剩余。@alg:dede-factor和@alg:dede-principal的程序给出了下表。

| $p$ | 范数为$p$的素理想 | 主 | $p \bmod 20$ |
| --- | --- | --- | --- |
| 2 | $P$ | 否 | 2 |
| 3 | $Q$, $Q'$ | 否 | 3 |
| 5 | $(\sqrt{-5})$ | 是 | 5 |
| 7 | $(7, \sqrt{-5} \pm 3)$ | 否 | 7 |
| 11、13、17、19 | 无 |  | 11、13、17、19 |
| 23 | $(23, \sqrt{-5} \pm 8)$ | 否 | 3 |
| 29 | $(3 + 2\sqrt{-5})$, $(3 - 2\sqrt{-5})$ | 是 | 9 |

对$p \ne 2, 5$，表格提示了这条规律。当$p \equiv 1, 3, 7, 9 \pmod{20}$时，存在范数为$p$的素理想，而当$p \equiv 1, 9 \pmod{20}$时它们是主理想。一半是容易的：若$p = a^2 + 5b^2$，则$p \equiv a^2 \pmod 5$，所以$p \equiv \pm 1 \pmod 5$。另外$p$是奇数，所以$a$和$b$中一个是偶数，另一个是奇数，且$p \equiv a^2 + b^2 \equiv 1 \pmod 4$。合起来，有$p \equiv 1$或$9 \pmod{20}$。类$1$中的第一个素数是$41 = 6^2 + 5$。
:::

::: solution exr:dede-lean
Mathlib 中的证明是一个实例。它结合了三个事实：主理想整环是诺特环，其非零素理想是极大理想，且它是积分闭的。最后一个性质通过唯一分解实现，如@ex:dede-dedekind所示。

```lean
import Mathlib

example (A : Type*) [CommRing A] [IsDomain A] [IsPrincipalIdealRing A] :
    IsDedekindDomain A := by
  exact IsPrincipalIdealRing.isDedekindDomain A
```
:::
