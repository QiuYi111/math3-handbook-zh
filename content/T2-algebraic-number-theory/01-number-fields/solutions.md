---
title: 答案与解法
---

## 自我检测

::: answer chk:nfld-opening
1. $(3 + \sqrt{-26})^3 = 27 + 27\sqrt{-26} - 9 \cdot 26 - 26\sqrt{-26} = -207 + \sqrt{-26}$，其范数是$207^2 + 26 = 35^3$，所以得到$x = 35$和$y = \pm 207$。
2. $35 = 5 \cdot 7 = (3 + \sqrt{-26})(3 - \sqrt{-26})$。这四个数的范数分别是$25$、$49$、$35$和$35$。其中某个数若有一个既不是单位、也不是它的相伴元的因子，那么该因子的范数是$5$或$7$。但$a^2 + 26b^2$只取$0, 1, 4, 9, 16, 25, 26, \dots$中的值，绝不会等于$5$或$7$。所以这四个数都不可约。
3. 我们需要$a^2 + cb^2 = 3$。结合$b = 0$，这是不可能的。所以$c \leq 3$，且$c = 2$与$1 + 2$配合可行，$c = 3$与$0 + 3$配合也可行。对于$c = 1$，我们需要$a^2 + b^2 = 3$，而它无解。答案是$c = 2$和$c = 3$。
:::

::: answer chk:nfld-fields
1. 不对。$\sqrt 2$的次数是$2$，它必须整除$3$。
2. $\theta^5 = \theta^3\theta^2 = 2\theta^2$。由$\theta^3 = 2$可得$\theta^{-1} = \theta^2/2$。
3. $1$与$u = 2$的向量是相关的，因为$u = 2 \cdot 1$。所以$k = 1$，算法返回$x - 2$。
:::

::: answer chk:nfld-integers
1. $\sqrt 7/2$的最小多项式是$x^2 - \tfrac74$，所以它不是整数。$(3 + \sqrt{-7})/2$是$x^2 - 3x + 4$的根，所以它是整数。$(1 + i)/\sqrt 2$的平方是$i$，所以它是$x^4 + 1$的根且是整数。
2. $(1 + \sqrt{-5})(1 - \sqrt{-5}) = 6$在理想中。
3. $b\theta^2 = (b\theta)\theta = (b + 3)\theta = b\theta + 3\theta = 3 + 3\theta + b$.
:::

::: answer chk:nfld-embeddings
1. 共轭是 $1 + \sqrt 2$ 和 $1 - \sqrt 2$。在 $\mathbb{Q}(\sqrt 2, \sqrt 3)$ 中，四个数 $\sigma_i(1 + \sqrt 2)$ 是相同的两个共轭，每个出现两次。
2. 这个域的次数是$4$，且$i$没有实像。因此$r_1 = 0$，其签名是$(0, 2)$。
3. $r_1 + 2r_2 = 5$给出$(5, 0)$、$(3, 1)$和$(1, 2)$。
:::

::: answer chk:nfld-basis
1. 不对。$\gamma = (\sqrt 2 + \sqrt 6)/2$的平方是$2 + \sqrt 3$，所以$\gamma$是$x^4 - 4x^2 + 1$的一个根且为整数。它在列表中的坐标是$0, \tfrac12, 0, \tfrac12$，这些坐标并非全在$\mathbb{Z}$中。
2. $\mathcal{O}_K \cong \mathbb{Z}^3$作为群成立，所以商有$2^3 = 8$个元素。
3. 用基$1, i$表示$1, a + bi$的矩阵，其行列式是$b$。所以$b = \pm 1$，且$a$是任意整数。
:::

::: answer chk:nfld-house
1. $\gamma = (1 + \sqrt 5)/2$的共轭是$\gamma$和$(1 - \sqrt 5)/2 = -1/\gamma$，所以 house 是$\gamma$。$1/\gamma$的共轭是$1/\gamma$和$-\gamma$，所以它的 house 也是$\gamma$。
2. 这个界限是 $\lvert a_1 \rvert \leq 3/2$，因此列表是 $x - 1$，$x$，$x + 1$。所有项都通过测试，该算法返回 $1, 0, -1$。
3. 不对。$\alpha$与其共轭的和是$\tfrac12$，积是$1$。最小多项式$x^2 - \tfrac12x + 1$不属于$\mathbb{Z}[x]$，所以$\alpha$不是代数整数；而每个单位根都是代数整数。
:::

::: answer chk:nfld-roots-of-unity
1. $\varphi(m)$必须整除$4$。可能的阶是$1, 2, 3, 4, 5, 6, 8, 10, 12$。
2. 根据第一个答案，$w_K$的可能偶数值是$2, 4, 6, 8, 10, 12$。由于$i \notin K$，$4 \nmid w_K$，并且由于$\sqrt{-3} \notin K$，$3 \nmid w_K$。由于$\zeta_5 \notin K$，$5 \nmid w_K$。因此$w_K = 2$。
3. $9$是奇数，所以 $w_K = 18$。
:::

## 练习题

::: solution exr:nfld-golden
设 $\alpha = (1 + \sqrt 5)/2$。其与共轭的和与积分别为 $1$ 和 $(1 - 5)/4 = -1$，所以 $\alpha$ 是 $x^2 - x - 1$ 的根。它是无理数，因此这就是它的最小多项式，且 $\alpha$ 为整数。对于 $\beta = (1 + \sqrt 3)/2$，其和为 $1$，积为 $(1 - 3)/4 = -\tfrac12$。最小多项式 $x^2 - x - \tfrac12$ 的一个系数不在 $\mathbb{Z}$ 中，所以 $\beta$ 不是整数（由 @prop:nfld-minimal-polynomial）。
:::

::: solution exr:nfld-inverse
设$\theta = \sqrt[3]{2}$。由$x^3 + 1 = (x + 1)(x^2 - x + 1)$和$\theta^3 = 2$得$(1 + \theta)(1 - \theta + \theta^2) = 3$。所以它的逆元是$\tfrac13 - \tfrac13\sqrt[3]{2} + \tfrac13\sqrt[3]{4}$。
:::

::: solution exr:nfld-signature-fourth
多项式$x^4 - 2$在$2$处可用艾森斯坦判别法判定为不可约。它的根是$\pm\sqrt[4]{2}$和$\pm i\sqrt[4]{2}$。所以嵌入把$\theta = \sqrt[4]{2}$映到这4个数，即对$k = 0, 1, 2, 3$有$u(\theta) \mapsto u(i^k\theta)$。其中两个根是实数，另外两个是一对共轭复数。符号差是$(2, 1)$。
:::

::: solution exr:nfld-norm-six
因为$-2 \equiv 2 \pmod 4$，整数就是范数为$a + b\sqrt{-2}$的$a^2 + 2b^2$。对$b = 0$，需要$a^2 \leq 6$，所以$a = 0, \pm 1, \pm 2$。对$b = \pm 1$，需要$a^2 \leq 4$，所以同样是$a = 0, \pm 1, \pm 2$。对$\lvert b \rvert \geq 2$，范数至少是$8$。所以共有$15$个数。范数$0$出现一次，范数$1$、$2$和$4$各出现两次，范数$3$和$6$各出现四次。在平面上，它们组成三排，每排五个点，都在半径为$\sqrt 6$的圆内。
:::

::: solution exr:nfld-minpoly
1. 设$c$为$m_\alpha$的系数（已化为最简形式）的最小公分母。则$cm_\alpha \in \mathbb{Z}[x]$。假设素数$p$整除它的所有系数。则$p$整除首项系数$c$，且$(c/p)m_\alpha$属于$\mathbb{Z}[x]$，与$c$的选择矛盾。所以$cm_\alpha$是本原的。多项式$h$也是首一的，因为$g$和$m_\alpha$都是首一的，同样的论证给出$e$。
2. 由高斯引理，$(cm_\alpha)(eh) = ce \cdot g$是本原的。但$ce$整除$ce \cdot g$的所有系数，因为$g \in \mathbb{Z}[x]$。所以$ce = 1$且$c = 1$，即$m_\alpha \in \mathbb{Z}[x]$。命题的另一方向就是定义。
:::

::: solution exr:nfld-square-root
1. $u$是$\mathcal{O}_K$上的首一多项式$x^2 - a$的根，因此它在$\mathcal{O}_K$上是整的。由@prop:nfld-fractions第3部分（以域$K(u)$代换$K$），它是整数：即$a$属于$\mathcal{O}_{K(u)}$。
2. $u^2 - 1 = \sqrt 2$，所以$(u^2 - 1)^2 = 2$，且$u$是$x^4 - 2x^2 - 1$的根。这些根满足$x^2 = 1 \pm \sqrt 2$。对符号$+$，它们是实数且无理；对符号$-$，它们不是实数，因此在$\mathbb{Q}$上没有一次因式。二次因式要么包含那对复数共轭根，要么包含两个实根。这两对根的乘积分别是$\sqrt 2 - 1$和$-1 - \sqrt 2$，都是无理数。因此该多项式不可约。其符号为$(2, 1)$。
3. $u$是$x^2 - a$的一个根，具有$a = u^2 \in \mathcal{O}_K$，因此这是第一部分。对于$2u$，该命题为假：$u = \tfrac12$具有$2u = 1$。
:::

::: solution exr:nfld-roots-sqrt2-i
数$\zeta_8 = (1 + i)/\sqrt 2$在$K = \mathbb{Q}(\sqrt 2, i)$中。又有$\zeta_8^2 = i$和$\zeta_8 + \zeta_8^{-1} = \sqrt 2$，所以$K = \mathbb{Q}(\zeta_8)$。由@ex:nfld-cyclotomic-w得$w_K = 8$，单位根恰为$\zeta_8$的幂，即$\pm 1$、$\pm i$和$(\pm 1 \pm i)/\sqrt 2$。
:::

::: solution exr:nfld-infinitely-many-primes
1. 设$\mathfrak{p}$为非零素理想。由@prop:nfld-fractions及$m \neq 1$，它包含一个正整数$m$。该理想是素理想，所以它包含$m$的某个素因子$p$。若它包含另一个素数$q$，它就会包含$1 = sp + tq$。
2. 扩张$\mathbb{Z} \subseteq \mathcal{O}_K$是整的。对每个素数$p$，存在$\mathcal{O}_K$的素理想$\mathfrak{p}$满足$\mathfrak{p} \cap \mathbb{Z} = (p)$。不同的$p$给出不同的理想，而素数有无穷多个。
3. $\mathcal{O}_K/\mathfrak{p}$是整环，并由@cor:nfld-ideal-rank可知它是有限的。在有限整环中，乘以$a \neq 0$是单射，因此也是满射，于是$a$有逆元。所以商环是域。
:::

::: solution exr:nfld-subring
1. 设$\alpha \in S$。则$\mathbb{Z}[\alpha] \subseteq S$，且$S$是$K$的子环，并且是有限生成的$\mathbb{Z}$-模。由A7，@thm:intx-integral-criteria，所以$\alpha$在$\mathbb{Z}$上是整的。环$\mathcal{O}_K$本身由@thm:nfld-integral-basis有限生成，因此它是最大的这类环。
2. 设$a_1/2^{k_1}, \dots, a_r/2^{k_r}$是$\mathbb{Z}[\tfrac12]$中的元素，$k$是最大的$k_i$。它们以整数为系数的任意和都在$2^{-k}\mathbb{Z}$中。而数$2^{-k-1}$不在其中。
:::

::: solution exr:nfld-denominator
1. 将$c\alpha^d + c_1\alpha^{d-1} + \dots + c_d = 0$乘以$c^{d-1}$。得到$(c\alpha)^d + c_1(c\alpha)^{d-1} + cc_2(c\alpha)^{d-2} + \dots + c^{d-1}c_d = 0$，这是一个首一且系数为整数的方程。
2. 使$k\alpha$为代数整数的整数$k$构成$\mathbb{Z}$的一个理想，因为$\mathcal{O}_K$是环。它由$m$生成，并且包含$c$，所以$m \mid c$。$\alpha$的最小多项式是$m_\alpha = x^d + b_1x^{d-1} + \dots + b_d$，其中$b_i = c_i/c$。$m\alpha$的最小多项式的系数是$m^ib_i$，由@prop:nfld-minimal-polynomial知它们属于$\mathbb{Z}$。所以$m^db_i = m^{d-i}m^ib_i \in \mathbb{Z}$，即对所有$i$，$c \mid m^dc_i$。数$c, c_1, \dots, c_d$的最大公约数是$1$，所以$1$是它们的整数线性组合，因此$c \mid m^d$。
3. 本原多项式是$8x^2 - 1$，所以$c = 8$。数$m\alpha = m/\sqrt 8$的平方是$m^2/8$，它是整数当且仅当$8 \mid m^2$。所以$m = 4$，且$4\alpha = \sqrt 2$。这里$4 \mid 8$，$8 \mid 16$。
:::

::: solution exr:nfld-roots-of-unity
1. 对素数幂$p^k$（$k \geq 1$），有$\varphi(p^k)^2/p^k = p^{k-2}(p - 1)^2$。对奇素数$p$，这不小于$(p - 1)^2/p > 1$。对$p = 2$，它等于$2^{k-2}$，当$k \geq 2$时至少为$1$，当$k = 1$时等于$\tfrac12$。$\varphi(m)^2$和$m$都是积性的，所以$\varphi(m)^2/m \geq \tfrac12$。
2. 设$\zeta \in K$的阶为$m$。则$\varphi(m) = [\mathbb{Q}(\zeta) : \mathbb{Q}]$整除$n$，所以$\sqrt{m/2} \leq n$且$m \leq 2n^2$。因此$\mu_K$包含在有限多个$m$所对应的$x^m - 1$的根组成的集合中，从而是有限的。作为$K^\times$的有限子群，它是循环群（A3，@prop:fab-field-cyclic）。它的生成元的阶为$w_K$，所以$w_K \leq 2n^2$。
3. $w_K$为偶数，且$\varphi(w_K) \mid 4$，所以$w_K \in \{2, 4, 6, 8, 10, 12\}$。由@ex:nfld-cyclotomic-w，域$\mathbb{Q}(\zeta_8)$、$\mathbb{Q}(\zeta_{10})$和$\mathbb{Q}(\zeta_{12})$的次数为$4$，且$w_K = 8, 10, 12$。全实域$\mathbb{Q}(\sqrt 2, \sqrt 3)$有$w_K = 2$。域$\mathbb{Q}(i, \sqrt 5)$和$\mathbb{Q}(\sqrt{-3}, \sqrt 5)$分别有$w_K = 4$和$w_K = 6$。对第一个域，$w_K$是$4$的倍数，所以它是$4$、$8$或$12$。若它是$8$或$12$，该域就会是$\mathbb{Q}(\zeta_8)$或$\mathbb{Q}(\zeta_{12})$，并包含$\sqrt 2$或$\sqrt 3$。而$\mathbb{Q}(i, \sqrt 5)$中的实数构成域$\mathbb{Q}(\sqrt 5)$，它两者都不包含。对第二个域，$w_K$为$6$或$12$，而若为$12$，该域又会包含$\sqrt 3$。
:::

::: solution exr:nfld-two-cos
设$\beta \in \mathbb{C}$是$x^2 - \alpha x + 1$的根，其中$\alpha \in \mathbb{C}$为某个共轭。则$\beta \neq 0$，且$\beta$在$\mathbb{Q}(\alpha)$的整数环上是整的，所以它是代数整数。设$L = \mathbb{Q}(\beta)$，其中$\alpha = \beta + 1/\beta$。对$L$的任一嵌入$\sigma$，数$\sigma(\beta)$是$x^2 - \sigma(\alpha)x + 1$的根，而$\sigma(\alpha)$是$\alpha$的共轭，所以它是实数且属于$[-2, 2]$。若$\lvert \sigma(\alpha) \rvert < 2$，两个根是一对复数共轭根，乘积为$1$，所以它们的模长为$1$。若$\sigma(\alpha) = \pm 2$，两个根都是$\pm 1$。所以$\beta$的所有共轭的模长都为$1$。由@thm:nfld-kronecker，$\beta$是单位根，即$\beta = e^{\pi ir}$，其中$r \in \mathbb{Q}$，并且$\alpha = \beta + \overline{\beta} = 2\cos(r\pi)$。

反之，设 $\alpha = 2\cos(r\pi) = \beta + \beta^{-1}$ 且 $\beta = e^{\pi ir}$。两个加数均为单位根，因此 $\alpha$ 是一个代数整数。$\mathbb{Q}(\beta)$ 的嵌入将 $\beta$ 映射到一个单位根 $\eta$，并将 $\alpha$ 映射到 $\eta + \eta^{-1} = 2\operatorname{Re}\eta \in [-2, 2]$。
:::

::: solution exr:nfld-plastic
1. 有理根只能是$\pm 1$，而$f(1) = f(-1) = -1$。所以三次多项式$f$不可约。导数$3x^2 - 1$在$\pm 1/\sqrt 3$处为零。局部极大值在$-1/\sqrt 3$处取得，其值为$\tfrac{2}{3\sqrt 3} - 1 < 0$。所以$f$在$(-\infty, 1/\sqrt 3]$上为负，之后递增。它有一个实根$\rho$，而$f(1) = -1 < 0 < 5 = f(2)$给出$1 < \rho < 2$。事实上$\rho \approx 1.3247$。
2. 其他的根是一对$\eta, \overline{\eta}$。三个根的乘积是$1$，所以$\lvert \eta \rvert^2 = 1/\rho < 1$。
3. $t_k = \rho^k + \eta^k + \overline{\eta}^k$是$\mathbb{Q}(\rho)$中一个整数的迹，所以它属于$\mathbb{Z}$（A7，@lem:intx-trace-integral）。$\rho^k$到$t_k$的距离不超过$2\lvert \eta \rvert^k = 2\rho^{-k/2}$，且趋于$0$。
:::

::: solution exr:nfld-resultant-sum
1. 设$\alpha_i$和$\beta_j$是$f$和$g$的根。由A5，@prop:splf-resultant-sum可知，$h(y) = \prod_{i,j}(y - \alpha_i - \beta_j)$是次数为$\deg f \cdot \deg g$的首一多项式，以$\alpha + \beta$为根。它的系数是$\mathbb{Z}$上关于$\alpha_i$和$\beta_j$的多项式，对$\alpha_i$对称，也对$\beta_j$对称。对称多项式定理在环$\mathbb{Z}$上成立（A5，@thm:splf-symmetric-fundamental）。所以每个系数是$\mathbb{Z}$上关于$f$和$g$的系数的多项式，而这些系数由@prop:nfld-minimal-polynomial属于$\mathbb{Z}$。这一论证没有用到$\mathcal{O}_K$是环。
2. 若$y = \sqrt 2 + \sqrt[3]{2}$，则$(y - \sqrt 2)^3 = 2$，即$y^3 + 6y - 2 = \sqrt 2(3y^2 + 2)$。此方程与其在$\sqrt 2 \mapsto -\sqrt 2$下的共轭相乘得$(y^3 + 6y - 2)^2 - 2(3y^2 + 2)^2 = 0$。所以
$$ h(y) = y^6 - 6y^4 - 4y^3 + 12y^2 - 24y - 4 . $$
3. 取$\prod_{i,j}(y - \alpha_i\beta_j)$。它是首一的，并以$\alpha\beta$为根。它的系数对$\alpha_i$对称，也对$\beta_j$对称，并且是$\mathbb{Z}$上关于这些量的多项式，所以第1部分可以逐字适用。
:::

::: solution exr:nfld-smallest-house
1. 多项式$x^n - 2$由艾森斯坦判别法可知不可约，其根的绝对值为$2^{1/n}$。所以存在一个次数为$n$、house 为$2^{1/n} > 1$的代数整数。由@thm:nfld-bounded，次数为$n$且 house 至多$2^{1/n}$的代数整数只有有限多个。其中大于$1$的最小 house 是$M_n$。
2. 对于$n = 1$，房子是$0, 1, 2, \dots$，所以$M_1 = 2$。设$\alpha$的度为$2$，其共轭为$\alpha'$，房子为$H > 1$。若$\lvert \alpha\alpha' \rvert \geq 2$，则$H^2 \geq 2$。否则$\alpha\alpha' = \pm 1$，因为它是非零整数。一个复共轭对会有$\lvert \alpha \rvert^2 = 1$，所以$\alpha$和$\alpha'$是实数，其绝对值分别为$H$和$1/H$。有理整数$\lvert \alpha + \alpha' \rvert$是$H + 1/H$或$H - 1/H$。在第一种情况下，它大于$2$，因此至少为$3$，且$H > 2$。在第二种情况下，它是正数，所以$H \geq 1 + 1/H$且$H \geq (1 + \sqrt 5)/2 > \sqrt 2$。因此$M_2 \geq \sqrt 2$，且第1部分给出等号。
3. 我们有 $(1 + 1/n)^n \geq 2$，所以 $M_n \leq 2^{1/n} \leq 1 + 1/n$。Dimitrov 的界限与 $e^t \geq 1 + t$ 给出 $M_n \geq 2^{1/(4n)} \geq 1 + (\log 2)/(4n)$。因此 $n(M_n - 1)$ 介于 $(\log 2)/4$ 和 $1$ 之间。下界证明超出了本书范围。
4. @alg:nfld-bounded与$B = 3/2$显示$M_3 \approx 1.1510$，关于$x^3 + x^2 - 1$和$x^3 - x^2 + 1$的根。这小于$2^{1/3} \approx 1.2599$。若$\rho$是$x^3 - x - 1$的实根，则$1/\rho$是$x^3 + x^2 - 1$的根，房子是$\sqrt\rho$。
:::

::: solution exr:nfld-four-squares
1. 对于一个实嵌入$\sigma$，$\sigma(\sum \beta_i^2) = \sum \sigma(\beta_i)^2 \geq 0$。该值不是$0$，因为和不等于$0$，且$\sigma$是单射的。
2. 共轭$2 \pm \sqrt 2$为正数。一个平方$(a + b\sqrt 2)^2 = a^2 + 2b^2 + 2ab\sqrt 2$含$a, b \in \mathbb{Z}$，其$\sqrt 2$项系数为偶数，因而平方和成立。$2 + \sqrt 2$项的系数是$1$。在$\mathbb{Q}(\sqrt 2)$中我们有
$$ \Bigl(\frac{\sqrt 2}{2}\Bigr)^2 + \Bigl(\frac{2 + \sqrt 2}{2}\Bigr)^2 = \frac{2 + 6 + 4\sqrt 2}{4} = 2 + \sqrt 2 . $$
3. $\mathbb{Q}$有一个嵌入，且为实嵌入。因此，完全正元素就是正分数$a/b = ab/b^2$，其中$a, b \geq 1$。由拉格朗日定理，$ab = \sum_{i=1}^4 c_i^2$，其中$c_i$是整数，所以$a/b = \sum_i (c_i/b)^2$。
4. $\mathbb{Q}(i)$没有实嵌入，因此条件为空，定理说明每个元素都是四个平方的和。这里两个就足够了：$z = \bigl(\tfrac{z+1}{2}\bigr)^2 - \bigl(\tfrac{z-1}{2}\bigr)^2 = \bigl(\tfrac{z+1}{2}\bigr)^2 + \bigl(\tfrac{i(z-1)}{2}\bigr)^2$。一般定理见Siegel的文章。
:::

::: solution exr:nfld-compute
示例程序中的函数`Bounded`找出$3$个次数为$1$的多项式、$9$个次数为$2$的多项式和$28$个次数为$3$的多项式。因此共有$3 + 18 + 84 = 105$个整数，其中一个是$0$。在次数为$3$时，界为$\lvert a_1 \rvert \leq 4$、$\lvert a_2 \rvert \leq 6$和$\lvert a_3 \rvert \leq 3$，程序检验了$9 \cdot 13 \cdot 7 = 819$个多项式。次数为$3$的整数没有一个的 house 等于$1$，这与@thm:nfld-kronecker一致：没有$m$满足$\varphi(m) = 3$。大于$1$的最小 house 约为$1.1510$，它来自$x^3 + x^2 - 1$和$x^3 - x^2 + 1$的根。
:::

::: solution exr:nfld-lean
```lean
import Mathlib.NumberTheory.NumberField.Basic

open NumberField in
example (x : 𝓞 ℚ) : ∃ n : ℤ, (x : ℚ) = n := by
  obtain ⟨n, hn⟩ := IsIntegrallyClosed.isIntegral_iff.mp x.isIntegral_coe
  exact ⟨n, by simpa using hn.symm⟩
```

第一行将$\mathbb{Z}$上的整数性转化为一个在$\mathbb{Q}$中的整数`n`，其像为`x`。第二行将这个像写成通常形式的`n`。
:::
