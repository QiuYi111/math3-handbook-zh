---
title: 答案与解法
---

## 自我检测

::: answer chk:lext-opening
1. $(1 + \sqrt3)(1 - \sqrt3) = -2$，$(3 + \sqrt3)(3 - \sqrt3) = 6$。所以两者的大小都是$2^{-1/2}$。
2. 我们需要 $\lvert a \rvert \leq 1$ 和 $\lvert b \rvert \leq 2^{1/2}$。由于 $\lvert b \rvert$ 是 $2$ 的整数指数幂，因此 $a$ 和 $b$ 都在 $\mathbb{Z}_2$ 中。所以答案是 $\mathbb{Z}_2 + \mathbb{Z}_2\sqrt2$。
3. 设$c \in \mathbb{Z}_7$，满足$c^2 = 2$。映射$\sqrt2 \mapsto c$和$\sqrt2 \mapsto -c$将$\mathbb{Q}(\sqrt2)$嵌入$\mathbb{Q}_7$，且每个映射都给出一个绝对值。
:::

::: answer chk:lext-norms
1. 我们有$\lvert y \rvert \leq \max(\lvert x \rvert, \lvert x - y \rvert)$，这给出了第一个不等式。从$\lvert x - y \rvert \leq \max(\lvert x \rvert, \lvert y \rvert)$得到第二个不等式。在$(1, 1)$处，两个范数都是$1$。在$(0, 1)$处，它们分别是$1$和$3$。
2. 对于一组基和最大范数，该映射满足$\lVert Ax \rVert \leq C\lVert x \rVert$，其中常数$C$取决于矩阵。所有范数都等价，所以这样的界对所有范数都成立。
3. 是的，元素$1, \alpha$是$L$相对于$K$的一个基的组成部分。在$L$中的收敛性，是指所有坐标的收敛性。
:::

::: answer chk:lext-extension
1. 数 $-1$是$\mathbb{Q}_5$中的平方数，因此 $\mathbb{Q}_5(i) = \mathbb{Q}_5$。答案依赖于根的选择 $i$。若 $i \equiv 3 \pmod 5$，则 $\lvert 2 + i \rvert = \frac15$；若 $i \equiv 2$，则 $\lvert 2 + i \rvert = 1$。$\mathbb{Q}$上的范数不是$\mathbb{Q}_5$上的范数。
2. 域$\mathbb{Q}$不完备。出问题的步骤是@cor:lhen-ends。元素$\frac{3 + \sqrt2}{3 - \sqrt2}$的范数是$1$，但它的极小多项式$x^2 - \frac{22}7x + 1$的系数不在$\mathbb{Z}_{(7)}$中。
3. $a$的所有共轭大小相同，且都小于$1$。各系数是共轭之积的和，只差一个符号。
:::

::: answer chk:lext-ef
1. 由$\sqrt3$得到的$e = 2$，由$i$得到的$f = 2$，因此次数是$4$。一组基是$1, i, \sqrt3, i\sqrt3$。
2. 次数$l$的情形：$(1, l)$和$(l, 1)$。
3. 两个完备化都是$\mathbb{F}_p((t))$，因为$t$和$t^{-1}$中的多项式在那里稠密。所以次数是$1$。
:::

::: answer chk:lext-newton-polygon
1. 这些点是$(0, 2)$、$(1, 2)$、$(3, 1)$、$(4, 0)$。从$(0, 2)$到$(4, 0)$的线段位于另两条线段之下。所以四个根的赋值都是$\frac12$。
2. 满足$0 < i < n$的点$(i, v(a_i))$必须位于从$(0, 1)$到$(n, 0)$的线段之上，这意味着$v(a_i) \geq 1$。所以这是埃森斯坦多项式的情形。
3. 余式多项式是$y^2 + 1 = (y + 1)^2$，命题对此没有说明。代入后得到$4(z^2 + z - 1)$，余式多项式为$y^2 + y + 1$。它在$\mathbb{F}_2$上不可约。所以$\mathbb{Q}_2(\sqrt5)$有$e = 1$和$f = 2$。
:::

::: answer chk:lext-krasner
1. 另一个共轭点的距离是$\lvert 2\sqrt3 \rvert = 1$。因此，引理适用于$\lvert b - a \rvert < 1$，例如$b = 5 + \sqrt3$。
2. 元素$a$不可分离。它没有其他共轭，因此条件@eq:lext-krasner对所有$b$成立。结论在$b = 0$处不成立，因为$a \notin K$。
3. 这里 $\rho = \lvert 2\sqrt5 \rvert = \frac12$ 和 $R = 1$，所以界是 $\frac14$。对于 $x^2 - 9$ 我们有 $\lVert g - h \rVert = \lvert 4 \rvert = \frac14$，而 $x^2 - 9$ 是可约的。
:::

::: answer chk:lext-several
1. 模$13$的立方数是$0, 1, 5, 8, 12$，而$10$不在其中。所以$x^3 - 10$模$13$不可约。只有一个素位，且$e = 1$、$f = 3$。
2. 当$m \equiv 1 \pmod 8$时，有两个素位，都满足$e = f = 1$。当$m \equiv 5 \pmod 8$时，有一个素位，且$e = 1$、$f = 2$。当$m \equiv 2, 3 \pmod 4$时，有一个素位，且$e = 2$、$f = 1$。
3. 对于$y \in L^\times$，对所有$w \mid v$取乘积，得$\lvert N_{L/\mathbb{Q}}(y) \rvert_v$。由乘积公式，对所有$v$取乘积，得$1$，其中用到有理数$N_{L/\mathbb{Q}}(y)$。
:::

::: answer chk:lext-galois
1. 这个群$D_w$的阶是$1$，且$L_w = K_v$。
2. 对于$p = 2$和$p = 3$，$2, 3, 6$中的任何一个都不是$\mathbb{Q}_p$中的平方，因此$D_w = G$的阶为$4$。对于$p = 5$，只有$6$是平方，且$D_w$的阶为$2$，并固定$\sqrt6$。对于$p = 23$，我们有$5^2 \equiv 2$和$7^2 \equiv 3$，因此$D_w$的阶为$1$。
3. 由@thm:lext-decomposition的第3部分可知，它不是伽罗瓦扩张。
:::

::: answer chk:lext-complex
1. 根据证明中的论证，$\mathbb{Q}_p(s_m)$包含$a_1, \dots, a_m$。它们都是阶为$p^{m!} - 1$的单位元的幂，且$a_m$就是其中之一。所以$\mathbb{Q}_p(s_m) = \mathbb{Q}_p(a_m)$。$a_m$的类的最小多项式次数为$m!$，它提升为$x^N - 1$的一个同次因式。所以次数为$m!$。
2. 在特征$p$的情形下。$\mathbb{F}_p((t))$的代数闭包的完备化是代数闭的，而且不只是对可分离扩张封闭。
3. 否。$\mathbb{Q}_p$的有限扩张是完备的，因此等于其自身的完备化。并集将包含于$\bar{\mathbb{Q}}_p \neq \mathbb{C}_p$之中。
:::

## 练习题

::: solution exr:lext-root-minus-three
数$-3 \equiv 5 \pmod 8$在$\mathbb{Q}_2$中不是平方数，在$\mathbb{Q}_3$中也不是平方数，因为它的赋值是奇数。所以两个扩张的次数都是$2$。$1 + \sqrt{-3}$的范数是$4$，由此得到大小$\lvert 4 \rvert_2^{1/2} = \frac12$和$\lvert 4 \rvert_3^{1/2} = 1$。$\sqrt{-3}$的范数是$3$，由此得到$1$和$3^{-1/2}$。事实上，$\frac{1 + \sqrt{-3}}2$是阶为$6$的单位元。
:::

::: solution exr:lext-quartic-polygon
这些点是$(0, 3)$、$(2, 1)$和$(4, 0)$，都是顶点。斜率是$-1$和$-\frac12$，每条边的长度都是$2$。所以两个根的赋值是$1$，两个根的赋值是$\frac12$。第一条边的余式多项式是$1 + y^2$，它在$\mathbb{F}_3$上不可约。所以它的因式有$e = 1$和$f = 2$。第二条边的因式有$e = 2$和$f = 1$。
:::

::: solution exr:lext-two-quadratic
数$2$不是模$5$的平方数。所以$\mathbb{Q}_5(\sqrt2)$有$f = 2$和$e = 1$，一致化元$5$和基$1, \sqrt2$。在$\mathbb{Q}_5(\sqrt5)$中，元素$\sqrt5$的赋值是$\frac12$。所以$e = 2$和$f = 1$，一致化元$\sqrt5$，基$1, \sqrt5$。
:::

::: solution exr:lext-quintic-valuations
在$\mathbb{Q}_5$上，顶点是$(0, 2)$、$(2, 1)$和$(5, 0)$。所以两个根的赋值是$\frac12$，三个根的赋值是$\frac13$。由@prop:lext-residual可知，次数为$2$和$3$的因式不可约，分别有$e = 2$和$e = 3$。在$\mathbb{Q}_2$上，点是$(0, 0)$、$(2, 1)$、$(5, 0)$。多边形有一条斜率为$0$的边，所有根的赋值都是$0$。
:::

::: solution exr:lext-dumas
1. 我们可以转到$K$的完备化，因为在那里不可约的多项式在$K$上也不可约。设$h = v(a_0) - v(a_n)$。由@thm:lext-newton-polygon，根$\alpha$的赋值是$\frac hn$，且这个分数已化为最简。所以$n$整除$K(\alpha)/K$的分歧指数，且$\alpha$的次数至少为$n$。
2. 设$v(a_n) = 0$，$v(a_0) = 1$，且对$0 < i < n$有$v(a_i) \geq 1$。从$(0, 1)$到$(n, 0)$的线段在$i > 0$处低于高度$1$。所以它就是牛顿多边形，且$1$与$n$互素。
3. 高度为$2$的点是$(0, 2)$、$(1, 2)$和$(3, 0)$。从$(0, 2)$到$(3, 0)$的线段在$1$处的高度是$\frac43$，所以它就是牛顿多边形。由于$2$与$3$互素，该多项式不可约。艾森斯坦判别法不适用，因为$4$整除常数项。
:::

::: solution exr:lext-exponential
1. 当$k = 0, \dots, 6$时，$1/k!$的赋值是$0, 0, -1, -1, -3, -3, -4$。顶点是$(0, 0)$、$(4, -3)$和$(6, -4)$。所以四个根的赋值是$\frac34$，两个根的赋值是$\frac12$。
2. 高度是$-v_p(k!)$。第一个斜率是$-m_1$，其中$m_1 = \max_{k \geq 1} \frac{v_p(k!)}k < \frac1{p - 1}$，而$m_1$是根的最大赋值。由于$p \mid n$，对所有$k < n$都有$v_p(n!) > v_p(k!)$。所以最后一条边下降，所有斜率都是负的。因此所有根的赋值都为正。
3. 选取一个整除$n$的素数$p$。如果有有理根，它的赋值将是整数$m$，且$0 < m < 1$。这是不可能的。
:::

::: solution exr:lext-not-equivalent
扩展$\mathbb{Q}$上绝对值的赋值是范数。设$y = 3 - \sqrt2$。则$y(3 + \sqrt2) = 7$。我们有$\lvert y \rvert_2 = \lvert 3 + c \rvert = 1$，因为$3 + c \equiv 6$。所以$y$在第一个映射下的像$3 - c$的赋值是$1$，且$\lvert y \rvert_1 = \frac17$。因此对所有$m$，有$\lvert y^m \rvert_1 = 7^{-m}$和$\lvert y^m \rvert_2 = 1$。不存在$a > 0$，使得对所有$x$都有$a\lvert x \rvert_2 \leq \lvert x \rvert_1$。
:::

::: solution exr:lext-gaussian-tensor
我们因式分解$x^2 + 1$。对于$p = 2$，代入$x = z + 1$得$z^2 + 2z + 2$，因此代数是域$\mathbb{Q}_2(i)$，含$e = 2$和$f = 1$。对于$p = 3$，该多项式在模$3$下不可约，所以它是域$\mathbb{Q}_3(i)$，含$e = 1$和$f = 2$。对于$p = 5$，存在$c \in \mathbb{Z}_5$，且满足$c^2 = -1$。该代数是$\mathbb{Q}_5 \times \mathbb{Q}_5$，由$i \mapsto (c, -c)$得出。元素$\frac12(1 \otimes 1 - i \otimes c)$被映射为$\frac12(1 - c^2, 1 + c^2) = (1, 0)$。
:::

::: solution exr:lext-krasner-root-two
1. 另一个共轭是$-\sqrt2$，其距离为$\lvert 2\sqrt2 \rvert = 2^{-3/2}$。因此，该引理对所有$r \leq 2^{-3/2}$成立。
2. 设$s = \lvert \sqrt{10} - \sqrt2 \rvert$，$t = \lvert \sqrt{10} + \sqrt2 \rvert$。则$st = \lvert 8 \rvert = 2^{-3}$，且这两个元素之差的大小为$2^{-3/2}$。若$s \neq t$，则较大的一个是$2^{-3/2}$，于是另一个也是$2^{-3/2}$。所以$s = t = 2^{-3/2}$。域$\mathbb{Q}_2(\sqrt{10})$不包含$\sqrt2$，因为$5$在$\mathbb{Q}_2$中不是平方数。对更大的$r$，取$b = \sqrt{10}$即可使该命题不成立。
:::

::: solution exr:lext-trace-onto
设$w_1, \dots, w_n \in \mathcal{O}_L$的类构成$\ell$在$k$上的一组基。由@thm:lext-ef，它们也是$\mathcal{O}_L$在$\mathcal{O}_K$上的一组基，因为$e = 1$。对于$y \in \mathcal{O}_L$，乘以$y$的矩阵模$\pi$约化为乘以$\bar y$在$\ell$上的矩阵。所以$\operatorname{Tr}_{L/K}(y)$的类是$\operatorname{Tr}_{\ell/k}(\bar y)$。对可分离扩张，迹不为零。所以存在$y$，使$u = \operatorname{Tr}_{L/K}(y)$是单位。对于$c \in \mathcal{O}_K$，得到$\operatorname{Tr}_{L/K}(cu^{-1}y) = c$。

对于$\mathbb{Q}_2(\sqrt2)$我们有$\mathcal{O}_L = \mathbb{Z}_2 + \mathbb{Z}_2\sqrt2$，而$a + b\sqrt2$的迹是$2a$。因此像为$2\mathbb{Z}_2$。
:::

::: solution exr:lext-one-side
1. 我们有$v(\alpha) = \frac hn$是最简形式。所以$n \mid e$，而$ef \leq n$得出$e = n$、$f = 1$。$\alpha^s\pi^t$的赋值是$\frac{sh}n + t = \frac1n$，这是最小的正数值。
2. 设 $h = v_L(\alpha)$。则 $v(\alpha) = \frac hn$为最简形式，且 $n$整除 $e(K(\alpha)/K)$。因此 $[K(\alpha) : K] \geq n$和 $K(\alpha) = L$。最小多项式的多边形有一边长为 @cor:lext-slopes。其斜率为 $-\frac hn$，终点为 $(n, 0)$，故起点为 $(0, h)$。
3. 设$\alpha^5 = 27$，所以$h = 3$且$n = 5$。取$s = 2$和$t = -1$，得到$\Pi = \alpha^2/3$。于是$\Pi^5 = 3^6/3^5 = 3$，最小多项式为$x^5 - 3$。
:::

::: solution exr:lext-finitely-between
1. 该扩张是可分的，并且包含于一个有限的伽罗瓦扩张$N$中$\mathbb{Q}_p$。位于$\mathbb{Q}_p$与$N$之间的各个域属于有限群的子群。
2. $L$的值群包含$v(\tau) = \frac1p$，所以$p \mid e$。$K$的剩余域是$\mathbb{F}_p(s)$；$L$的剩余域包含$s$的一个$p$次根，所以$p \mid f$。次数至多为$p^2$。因此$e = f = p$，且次数为$p^2$。
3. 我们有$(\sigma + c\tau)^p = s + c^pt \in K$。所以$M_c = K(\sigma + c\tau)$的次数至多为$p$。若$M_c = M_{c'}$满足$c \neq c'$，则该域包含$(c - c')\tau$，所以它也包含$\tau$和$\sigma$。于是它就是$L$，其次数为$p^2$。这导致矛盾。域$K$是无限的。
:::

::: solution exr:lext-fourth-root
1. 在$2$处，多项式$x^4 - 2$有一条斜率为$-\frac14$的边。所以存在一个位，满足$e = 4$和$f = 1$，其完备化为$\mathbb{Q}_2(\sqrt[4]2)$。多项式$x^4 - 2$在特征为$5$的域中的根的阶为$16$，因为$2$的阶为$4$。满足$16 \mid 5^d - 1$的最小$d$是$4$，所以该多项式模$5$不可约。存在一个位，满足$e = 1$和$f = 4$。在$7$处有$x^4 - 2 \equiv (x - 2)(x + 2)(x^2 + 4)$，且$-4 \equiv 3$不是模$7$的平方。所以有三个位，满足$e = 1$和$f = 1, 1, 2$。
2. $2 - \alpha$的范数是$2^4 - 2 = 14$。在$2$处有$v(\alpha) = \frac14 < v(2)$，所以$\lvert 2 - \alpha \rvert_w = 2^{-1/4}$。四次方是$\frac12 = \lvert 14 \rvert_2$。在$7$处，设$c \in \mathbb{Z}_7$是满足$c \equiv 2$的根。在$\alpha \mapsto -c$下，元素$2 + c$是单位。对于次数为$2$的位，$2 - \alpha$的范数是$4 + c^2 \equiv 1$，它是单位。我们有$(2 - c)(2 + c)(4 + c^2) = 16 - c^4 = 14$。所以$\alpha \mapsto c$对应的位有$\lvert 2 - \alpha \rvert_w = \lvert 14 \rvert_7 = \frac17$，其余的值为$1$。乘积是$\frac17 = \lvert 14 \rvert_7$。
:::

::: solution exr:lext-cp-invariants
1. 由@prop:lcmp-invariants可知，可将$\mathbb{C}_p$替换为$\bar{\mathbb{Q}}_p$。值群由@cor:lext-conjugates生成为$p^{\mathbb{Q}}$。剩余域是各有限扩张的剩余域的并，所以它是$\mathbb{F}_p$上的代数扩张。对所有$n$，它包含阶为$p^n - 1$的单位根的类，因而包含所有域$\mathbb{F}_{p^n}$。
2. 域$\bar{\mathbb{Q}}_p$在$\mathbb{C}_p$中稠密。设$\beta \in \bar{\mathbb{Q}}_p$，它关于$\mathbb{Q}_p$的最小多项式为$g(x)$。若$h \in \mathbb{Q}[x]$是次数相同的首一多项式，且接近$g(x)$，则@lem:lext-continuity给出$h(x)$的一个接近$\beta$的根。代数数是可数的（@prop:aclo-countable）。
3. 选择$c \in \mathbb{C}_p$，满足$0 < \lvert c \rvert \leq r$。对于阶与$p$互素的不同单位根$\zeta$和$\zeta'$，我们有$\lvert c\zeta - c\zeta' \rvert = \lvert c \rvert$。这样的单位根有无穷多个。所以该球包含一个没有收敛子列的序列。
:::

::: solution exr:lext-henselian-unique
**扩张存在。**设$\hat K$是$K$的完备化。设$L$是$K$的有限扩张；它可嵌入$\hat K$在$K$上的一个代数闭包中。那里的绝对值给出$L$上的一个绝对值。

1. 假设扩张唯一。那么$\bar K$只有一个绝对值延拓$K$的绝对值，且对$K$上的每个自同构$\sigma$，有$x \mapsto \lvert \sigma(x) \rvert$与它相等。设$g \in \mathcal{O}[x]$是首一不可约多项式，其根$\alpha_1, \dots, \alpha_n$在$\bar K$中。这些根的大小至多为$1$，且它们共轭。自同构$\sigma$给出$\bar K$的剩余域在$k$上的一个自同构。所以这些类$\bar\alpha_i$在$k$上共轭，且都有相同的最小多项式$r(x)$。$\bar g(x)$的每个不可约因式都有一个根$\bar\alpha_i$，所以$\bar g(x)$是$r(x)$的幂。

    现在设$f \in \mathcal{O}[x]$是首一多项式，且$\bar f(x)$有一个单根$\bar a \in k$。多项式$f(x)$在域$K$上的首一不可约因式，其根的模至多为$1$，因此它们属于$\mathcal{O}[x]$。其中一个因式$g(x)$的约化有根$\bar a$。它是$x - \bar a$的幂；又因为该根是单根，所以$\bar g(x) = x - \bar a$。因此$g(x)$的次数为$1$，其根位于$\mathcal{O}$中类$\bar a$内。所以$\mathcal{O}$是亨泽尔的。
2. 假设有限扩张$L/K$的绝对值有两个不同的延拓。若$K$的特征为$p$，则每个$y \in L$都有某个幂$y^{p^m}$在$K$上可分。所以这两个绝对值在最大可分子扩张上不同。该子扩张位于$K$的一个有限伽罗瓦扩张$N$中，且两个绝对值都能延拓到$N$。所以$N$在$v$上至少有两个位。绝对值$v$不是平凡的，因为平凡绝对值在有限扩张上只有一种延拓。

    设$w$、$D_w$和$Z$如练习所述。群$D_w = \operatorname{Gal}(N/Z)$传递地置换$N$在$w|_Z$上的各位，并固定$w$。所以$N$在$v$上的一个位$w' \neq w$，其对$Z$的限制不同于$w|_Z$。由$Z$上的弱逼近（@thm:labs-weak-approximation）可知，存在如练习所述的$b \in Z$。

    对$\sigma \in D_w$有$\sigma(b) = b$。对$\sigma \notin D_w$有$\lvert \sigma(b) \rvert_w = \lvert b \rvert_{\sigma^{-1}w} < 1$，而$\lvert b \rvert_w = 1$。所以$b$的所有共轭中，除$b$外，它们在$w$处的模都小于$1$；而且至少还有一个共轭。 $b$关于$K$的最小多项式$g(x)$的系数属于$\mathcal{O}$，约化后为$x^{m - 1}(x - 1)$，其中$m \geq 2$。所以$1$是约化多项式的单根。若$\mathcal{O}$是亨泽尔的，则$g(x)$在$K$中有一个根。但$g(x)$是不可约的，次数为$m \geq 2$。所以$\mathcal{O}$不是亨泽尔的。
:::

::: solution exr:lext-not-spherical
1. 我们可以用不超过 $r_n$ 的最大 $\lvert x \rvert$ 来替代 $r_n$，且圆盘不变。然后 $r_1 \geq r_2 \geq \dots$，因为 $D_{n+1} \subseteq D_n$。如果 $r_n$ 不趋于 $0$，那么从某个 $n$ 起它们保持不变。从此以后，圆盘相等，因为每个圆盘的每一点都是中心。如果 $r_n \to 0$，则中心 $a_n$ 构成一个柯西序列。其极限位于所有圆盘中，因为这些圆盘是闭集。
2. 由@exr:lext-cp-invariants可知，存在一个可数稠密子集$\{c_1, c_2, \dots\}$。设$r_n = p^{1/n}$。该序列递减至$1$。设$D_1$为半径为$r_1$、以$c_1 \notin D_1$为中心的圆盘。若给定中心为$a$的$D_{n - 1}$，选取$y \in \mathbb{C}_p$满足$\lvert y \rvert = r_{n - 1}$。以$a$和$a + y$为中心、半径为$r_n < r_{n - 1}$的圆盘均位于$D_{n - 1}$内，且无公共点。因此其中一个不包含$c_n$，我们将其取为$D_n$。

    假设$x$包含于所有$D_n$之中。存在$m$具有$\lvert x - c_m \rvert \leq 1$。由于$1 < r_m$和$x \in D_m$，得到$c_m \in D_m$。这是一矛盾。
:::

::: solution exr:lext-compute-degrees
表格统计了$99$个多项式，类型是因式的配对$(e, f)$。

| 因子 $(e, f)$ | $p = 2$ | $p = 3$ |
|---|---|---|
| $(1, 1)$, $(1, 1)$, $(1, 2)$ | $25$ | $9$ |
| $(1, 1)$, $(1, 1)$, $(2, 1)$ | $1$ | $5$ |
| $(1, 1)$, $(1, 3)$ | $0$ | $28$ |
| $(1, 1)$, $(3, 1)$ | $16$ | $17$ |
| $(1, 2)$, $(1, 2)$ | $0$ | $12$ |
| $(1, 4)$ | $25$ | $21$ |
| $(2, 2)$ | $2$ | $1$ |
| $(4, 1)$ | $28$ | $6$ |
| 未决定 | $2$ | $0$ |

在每个已确定的例子中，乘积$ef$之和为$4$。对于$p = 2$，当$a$为奇数时，由$\bar g(x)$可直接看出该情形。若$b$也为奇数，则$\bar g(x) = x^4 + x + 1$不可约。若$b$为偶数，则$\bar g(x) = x(x + 1)(x^2 + x + 1)$。

该算法对$p = 2$不能判定$x^4 + 4x + 4$和$x^4 + 8x + 4$。多边形有一条斜率为$-\frac12$的边，剩余多项式是$\mathbb{F}_2$上的$y^2 + 1 = (y + 1)^2$。为了判定，设$\alpha$是$x^4 + ax + 4$的一个根，满足$a = 4$或$a = 8$，于是$v(\alpha) = \frac12$。我们有
$$ (\alpha^2 + 2\alpha + 2)(\alpha^2 - 2\alpha + 2) = \alpha^4 + 4 = -a\alpha . $$
两个因式的差是$4\alpha$，赋值为$\frac52$。若两个因式的赋值不同，较小的就是$\frac52$，它们的和就大于$5$。但和是$v(a) + \frac12 \leq \frac72$。所以两个赋值相等，分别是$a = 4$的$\frac54$和$a = 8$的$\frac74$。因此$4$整除$e$，且两个多项式都不可约，其中$e = 4$和$f = 1$。
:::

::: solution exr:lext-lean-spectral
```lean
import Mathlib.Analysis.Normed.Unbundled.SpectralNorm

variable {K L : Type*} [NontriviallyNormedField K] [Field L] [Algebra K L]

theorem spectral_extends (c : K) :
    spectralNorm K L (algebraMap K L c) = ‖c‖ :=
  spectralNorm_extends c

theorem spectral_sqrt [IsUltrametricDist K] [Algebra.IsAlgebraic K L]
    {a : L} {c : K} (h : a ^ 2 = algebraMap K L c) :
    spectralNorm K L a = ‖c‖ ^ (1 / 2 : ℝ) := by
  have h2 : spectralNorm K L a ^ 2 = ‖c‖ := by
    rw [← isPowMul_spectralNorm a one_le_two, h, spectralNorm_extends]
  rw [← h2, ← Real.sqrt_eq_rpow, Real.sqrt_sq (spectralNorm_nonneg a)]
```
第一个定理是 Mathlib 中的一个引理。对于第二个定理，我们使用幂法则，`isPowMul_spectralNorm`：$a^m$的谱范数是$a$的谱范数的$m$次幂。因此$\lvert a \rvert^2 = \lvert c \rvert$，我们再开平方。幂法则不需要完备域。在 Mathlib 中，两个元素的乘积法则为`spectralMulAlgNorm`，而此处$K$必须完备，如@thm:lext-extension所示。
:::
