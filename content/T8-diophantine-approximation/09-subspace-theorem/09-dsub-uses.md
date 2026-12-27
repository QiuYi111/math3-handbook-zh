---
title: 用途
---

@fig:dsub-uses展示了本节以及使用该定理的各章的结果。

::: figure fig:dsub-uses {fig=t8-dsub-uses width=0.9}
依赖子空间定理的结果。实线框表示依赖情形$n = 3$，本章已证明；虚线框表示依赖已陈述的部分。
:::

## 范型

设$K = \mathbb{Q}(\alpha, \beta)$为次数为$d$的数域，且$1, \alpha, \beta$在$\mathbb{Q}$上线性无关。设$\sigma_1, \dots, \sigma_d$为$K$到$\mathbb{C}$的嵌入，并设$L(x) = x_1 + \alpha x_2 + \beta x_3$，以及$L^{(j)}(x) = x_1 + \sigma_j(\alpha)x_2 + \sigma_j(\beta)x_3$。*范型*是
$$ N(x) = L^{(1)}(x)\cdots L^{(d)}(x) = N_{K/\mathbb{Q}}(L(x)) , $$
这是一个具有有理系数的形式。**范型方程**是$N(x) = m$，其中$m \in \mathbb{Q}$、$m \neq 0$，且$x \in \mathbb{Z}^3$。由于$L$在$\mathbb{Q}^3$上是单射，所以当$x \neq 0$时$N(x) \neq 0$。

::: corollary cor:dsub-norm-form (三元范型方程) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
设$d \geq 4$，并假设形式$L^{(j)}$中任意三个都线性无关。则$N(x) = m$的解位于有限多个平面中。若$d \geq 5$，则解只有有限多个。若$d = 4$，则除有限多个解外，其余解都位于有限多个平面中，且在每个这样的平面上，$N$是一个二元二次型的平方的常数倍。
:::

::: proof
*平面。* 存在$c > 0$，使得任意三个形式满足$\max(\lvert L^{(i)}(x)\rvert, \lvert L^{(j)}(x)\rvert, \lvert L^{(k)}(x)\rvert) \geq c\lvert x\rvert$。设$x$为解，设$L^{(i)}, L^{(j)}, L^{(k)}$为在$x$处取值最小的三个形式。其他所有值都至少为$c\lvert x\rvert$，所以
$$ \lvert L^{(i)}(x)L^{(j)}(x)L^{(k)}(x)\rvert \leq \lvert m\rvert(c\lvert x\rvert)^{3-d} < \lvert x\rvert^{-1/2} $$
当$\lvert x\rvert$很大时。对于有限多个三元组中的每一个，@thm:dsub-three连同@rem:dsub-complex把这些$x$放入有限多个真子空间中。每个真子空间都位于一个平面内。

*直线。* 在直线$\mathbb{Q}t$上，取本原的$t$，则$N(kt) = k^dN(t)$，所以至多有两个整数$k$给出解。

*一个平面。* 设$T$为一个平面，$t_1, t_2$为格$T \cap \mathbb{Z}^3$的一组基，且$\gamma = L(t_2)/L(t_1) \in K$。则$L(at_1 + bt_2) = L(t_1)(a + b\gamma)$，且$\gamma \notin \mathbb{Q}$。设$e = [K : \mathbb{Q}(\gamma)]$和$f = d/e$。在$T$上，形式$L^{(j)}$是$\sigma_j(L(t_1))(a + b\sigma_j(\gamma))$。两个这样的限制成比例，当且仅当$\sigma_j(\gamma)$一致，并且每个值$\sigma_j(\gamma)$对$e$个指标$j$出现。三个成比例的限制将来自三个线性相关的形式，因为在$T$上取零的形式构成一个维数为$1$的空间。所以$e \leq 2$，且
$$ N(at_1 + bt_2) = N(L(t_1))\,g(a, b)^e , \qquad g(a, b) = N_{\mathbb{Q}(\gamma)/\mathbb{Q}}(a + b\gamma) , $$
其中$g$是次数为$f$的二元形式，是$f$个两两不成比例的形式的乘积。

若$f \geq 3$，则第一步的方法在$T$中成立。这些$f$个形式中任意两个的最大值至少为$c'\lvert(a, b)\rvert$，且$g(a, b)$至多取两个值。所以最小的形式至多为$C\lvert(a, b)\rvert^{1-f}$，并且它与任何其他形式的乘积在$\lvert(a, b)\rvert$充分大时小于$\lvert(a, b)\rvert^{-1/2}$。由@prop:dsub-two和@rem:dsub-complex，$T$中的解位于有限条直线上，因此只有有限多个。

若$d \geq 5$，则$f \geq 3$在所有情形下成立：$d = 5$推出$e = 1$，而$d \geq 6$给出$f \geq d/2 \geq 3$。若$d = 4$，则满足$e = 1$的平面只有有限多个解；在其余情形下，有$f = 2$和$N = N(L(t_1))g^2$。
:::

对于$L = x + y\sqrt2 + z\sqrt3$，四个形式$x \pm \sqrt2\,y \pm \sqrt3\,z$满足假设：每个三元组的行列式为$\pm4\sqrt6$。在$z = 0$上，有$\gamma = \sqrt2$、$e = 2$和$N = (x^2 - 2y^2)^2$。因此，在$(3, 2, 0)$、$(17, 12, 0)$以及佩尔方程的所有解处，都有$N = 1$。平面$y = 0$和$x = 0$的表现相同，对应点分别为$(2, 0, 1)$和$(0, 1, 1)$。

::: example ex:dsub-cube-root (次数三)
设$\theta = \sqrt[3]2$，$L = x + \theta y + \theta^2z$，所以$d = 3$，推论不适用。范数形式为$x^3 + 2y^3 + 4z^3 - 6xyz$，在$(1, 1, 1)$处等于$1$。所以$\varepsilon = 1 + \theta + \theta^2$是单位，它的幂给出$N(x) = 1$的解$(5, 4, 3)$、$(19, 15, 12)$、$(73, 58, 46)$、$\dots$。这些解不在任何有限个平面中。事实上，$\varepsilon$的另外两个共轭的绝对值为$\varepsilon^{-1/2} < 1$。所以对于$a \in \mathbb{Z}^3$、$a \neq 0$，在$\varepsilon^k$的点处，$a \cdot x$的值为$\varepsilon^k(\frac{a_1}3 + \frac{a_2\theta^2}6 + \frac{a_3\theta}6) + O(1)$，其括号不等于$0$，并且它只对有限多个$k$取值为$0$。
:::

## 代数数的数字

设$b \geq 2$，$0 < \xi < 1$，其$b$进制数字为$0.a_1a_2a_3\ldots$。设$p(n)$为长度为$n$的不同块$a_{k+1}\cdots a_{k+n}$的个数。有理数的$p(n)$有界。据认为，对每个无理代数数$\xi$，都有$p(n) = b^n$；但截至2026年12月25日，在我们所知经同行评审的文献中，还没有对任何这样的数证明这一点。

::: theorem thm:dsub-adamczewski-bugeaud (Adamczewski 与 Bugeaud) {lean="none: rests on the p-adic subspace theorem, which is not in Mathlib"}
若$\xi$是代数无理数，则$p(n)/n \to \infty$。
:::

这是**Adamczewski-Bugeaud 定理**[@adamczewskibugeaud2007]。我们证明用到@thm:dsub-p-adic的那一步。词$UV^w$带实数$w > 1$，是$U$后接$\lfloor w\rfloor$个$V$，再接$V$的前$\lceil(w - \lfloor w\rfloor)\lvert V\rvert\rceil$个字母。他们的组合引理[@adamczewskibugeaud2007]如下。设$\xi$为无理数，且对无穷多个$n$有$p(n) \leq \kappa n$。则存在$w > 1$和$C$，使得对无穷多对词，$\xi$的数字以$UV^w$开头，其中$\lvert V\rvert \to \infty$和$\lvert U\rvert \leq C\lvert V\rvert$。

::: proposition prop:dsub-repetitions (开头附近有重复的块) {lean="none: rests on the p-adic subspace theorem, which is not in Mathlib"}
设$\xi$为无理数，$w > 1$，$C \geq 0$。若对无穷多对词，$\xi$的数字以$UV^w$开头，且$\lvert V\rvert \to \infty$和$\lvert U\rvert \leq C\lvert V\rvert$，则$\xi$是超越数。
:::

::: proof
设$r = \lvert U\rvert$，$s = \lvert V\rvert$。数字串为$UVVV\ldots$的数$\rho$等于$p/(b^{r+s} - b^r)$，其中$p$为整数，并且$\xi$与$\rho$至少有前$r + ws$位数字相同。所以
$$ \bigl\lvert(b^{r+s} - b^r)\xi - p\bigr\rvert \leq b^{r+s}\,b^{-r-ws} = b^{-(w-1)s} . $$
取$K = \mathbb{Q}$，$S = \{\infty\}\cup\{\ell : \ell \mid b\}$，$x = (b^{r+s}, b^r, p)$。在$\infty$处取形式$x_1$、$x_2$、$\xi x_1 - \xi x_2 - x_3$；在每个素数$\ell \mid b$处取形式$x_1$、$x_2$、$x_3$。每个系统都相互独立。由于$\lvert p\rvert_\ell \leq 1$和$\prod_{\ell\mid b}\lvert b\rvert_\ell = b^{-1}$，@eq:dsub-p-adic中的乘积至多为
$$ b^{r+s}\,b^r\,b^{-(w-1)s}\cdot b^{-(r+s)}b^{-r} = b^{-(w-1)s} . $$
又有$H(x) \leq \lvert x\rvert \leq b^{r+s} \leq b^{(C+1)s}$，所以该乘积小于$H(x)^{-\delta}$，其中$\delta = (w-1)/(2(C+1))$。若$\xi$是代数数，则@thm:dsub-p-adic会把这些点中的无穷多个放在同一个平面$z_1x_1 + z_2x_2 + z_3x_3 = 0$上。除以$b^{r+s}$，并令$s \to \infty$，可得$z_1 + z_3\xi = 0$。由于$p/b^{r+s} \to \xi$，所以$z_1 = z_3 = 0$，进而$z_2 = 0$。这是矛盾。
:::

利用组合引理可得@thm:dsub-adamczewski-bugeaud。

::: example ex:dsub-thue-morse (Thue-Morse 数)
设$\mu$是词上的映射$0 \mapsto 01$、$1 \mapsto 10$，并设$t = 0110100110010110\ldots$为 Thue-Morse 序列，因此$\mu(t) = t$。设$\xi = 0.0110100110\ldots$以$2$为底，$\xi = 0.41245\ldots$。由于$t$以$0110$和$\mu^j(t) = t$开头，所以它以$\mu^j(0)\mu^j(1)\mu^j(1)$开头。这正是$UV^2$，其中$\lvert U\rvert = \lvert V\rvert = 2^j$。下面我们证明$\xi$是无理数，于是由@prop:dsub-repetitions和$w = 2$、$C = 1$可知$\xi$是超越数。

这里$t_{2n} = t_n$和$t_{2n+1} = 1 - t_n$。设$P$为最小的最终周期。若$P = 2Q$，则当$n$充分大时有$t_n = t_{2n+2Q} = t_{n+Q}$，这与$P$的选取矛盾。若$P = 2Q + 1$，则由$t_{2n+1+P} = t_{2n+1}$和$t_{2n+P} = t_{2n}$可知，当$n$充分大时有$t_{n+Q+1} = 1 - t_n = t_{n+Q}$。所以$t$最终为常数，这与$t_{2n+1} = 1 - t_{2n}$矛盾。
:::

## 递推数列的商

Corvaja 和 Zannier [@corvajazannier2002] 研究了两个线性递推式的商$F(n)/G(n)$，该商对无穷多个$n$都取值于一个有限生成环。在*线性递推*中，每一项都是其前面固定若干项的固定线性组合。在关于根的一个条件下，他们证明了该商可表示为一个线性递推式乘以一个多项式。下面给出一个特例。

::: theorem thm:dsub-corvaja-zannier (科尔瓦贾和赞尼尔) {lean="none: rests on the p-adic subspace theorem, which is not in Mathlib"}
设$a, b \geq 2$为整数。若对无穷多个$n \geq 1$有$a^n - 1$整除$b^n - 1$，则$b$是$a$的幂。
:::

他们的证明把@thm:dsub-p-adic用于$(b^n - 1)\sum_{k\geq1}a^{-kn}$的展开式，其中位置集合为$\infty$，素数为整除$ab$的素数。

::: check chk:dsub-uses
1. 计算@ex:dsub-cube-root的范数形式在$N(5, 4, 3)$处的值。
2. 在@cor:dsub-norm-form的证明中，为什么$d = 5$推出$e = 1$？
3. 将$\xi = 0.\overline{01}$以$2$为底表示成分数，并说明为何@prop:dsub-repetitions不适用于它。
:::
