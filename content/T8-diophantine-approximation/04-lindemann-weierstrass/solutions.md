---
title: 答案与解法
---

## 自我检测

::: answer chk:dlwt-opening
1. 将$\prod(x - \zeta y)$在单位根上求积，得$x^3 - y^3$。取$x = 1$和$y = e$，得到$1 - e^3$。
2. 不是。由于$\sqrt8 = 2\sqrt2$，这些指数在$\mathbb{Q}$上线性相关，而且$e^{\sqrt8} = (e^{\sqrt2})^2$。
3. 该张成空间的基是$\gamma_1 = 1$，坐标为$\frac12$和$-\frac13$。取$d = 6$，得到$\delta_1 = \frac16$、$k_{11} = 3$和$k_{21} = -2$。最小的$M$是$2$。
:::

::: answer chk:dlwt-ring
1. 交叉项相消，乘积为 $[2\sqrt2] - [0]$。值为 $(e^{\sqrt2} - 1)(e^{\sqrt2} + 1)$ 和 $e^{2\sqrt2} - 1$。它们相等。
2. $1 - 5i \prec 1 + 5i \prec 2 - i \prec 2$. 这些数$1 \pm 5i$具有较小的实部。
3. 设$\lambda, \lambda'$是$A$的最大指数，$\mu, \mu'$是$A'$的最小指数。@lem:dlwt-no-zero-divisors的证明对最小指数也成立。所以$\lambda + \lambda'$和$\mu + \mu'$是$[0]$的指数，且两者都$0$。由于$\mu \preceq \lambda$和$\mu' \preceq \lambda'$，由@lem:dlwt-order得到$\mu = \lambda$。所以$A$只有一项。
:::

::: answer chk:dlwt-reduction
1. 系数是整数，所以 $B = A$。然后 $C = (2 - [\sqrt5])(2 - [-\sqrt5]) = 5 - 2[\sqrt5] - 2[-\sqrt5]$。因此 $n = 3$，系数为 $5$、$-2$、$-2$。
2. 第一个是完整的：$\frac12$是它的共轭，$i$和$-i$具有相同的系数。第二个缺少$\sqrt[3]{2}$的另外两个共轭。第三个的系数不是整数。
3. 当一个乘积的值为零时，是因为其中一个因数的值为零。
:::

::: answer chk:dlwt-integrals
1. 次数是 $np - 1 = 14$。零点在 $\alpha_i$处的阶数为 $4$，其余两个零点的阶数为 $5$。
2. 它使得在$\alpha_k$处展开的所有系数都是代数整数。共有$np - 1$个一次因式，每个因式对应一个$l$。
3. $J_1 = 4(e^{\sqrt2} + e^{-\sqrt2}) - (20 + 4\sqrt2) = 17.4254\ldots - 25.6568\ldots = -8.2313\ldots$这不等于$-25.6568\ldots$，因为$C$的值不为零。
:::

::: answer chk:dlwt-proof
1. 由$\alpha_1 = 0$、$\alpha_2 = 2$和$l = 1$可得$D_1 = -2$、$D_2 = 2$、$D = -4$和$b = -2$。该证明避开了素数$2$。
2. 指数$\alpha_1 = 0$被$\mathbb{Q}(\sqrt2)$的两个自同构固定，因此$J_1$也被固定。另一个自同构将$\alpha_2$映射到$\alpha_3$，并将$J_2$映射到$J_3 \neq J_2$。
3. 在@eq:dlwt-permutation中，$\beta_k$被替换为$\beta_{\tau(k)}$，因此$J_i$的和变为$J_{\tau(i)}$的和。
:::

::: answer chk:dlwt-consequences
1. 第一个和最后一个。最后一个的正式和是$\frac{1}{4i}([2i] - [-2i])$。第二个数是$1$，第三个是$3$。
2. 不对。数$\pi^2$是超越数，因此指数$\pm i\pi^2$不是代数数。
3. 弦 $1 = 2\sin\frac s2$ 给出 $s = \frac\pi3$ 或 $s = \frac{5\pi}{3}$。半径和弦是代数的，所以 $s$ 是超越的，依据 @prop:dlwt-arcs。这又是林德曼定理。
:::

::: answer chk:dlwt-e-functions
1. 这里 $a_{2k} = (-1)^k$ 和 $a_{2k+1} = 0$。所有 $a_n$ 都是绝对值不超过 $1$ 的整数，且 $\cos'' + \cos = 0$。
2. 对于$k = 2$我们得到$a_4 = \frac{1}{16}\binom42 = \frac38$。检验：$\frac38 \cdot \frac{1}{4!} = \frac{1}{64} = \frac{1}{(2!)^2 2^4}$。
3. 每个$f_i$在$0$处的值是代数数$a_0$。因此，在$0$处的值永远不代数无关。
:::

::: answer chk:dlwt-schanuel
1. $1$、$\sqrt2$、$e$、$e^{\sqrt2}$中有两个是代数无关的。前两个是代数的，因此这两个是$e$和$e^{\sqrt2}$。这由@thm:dlwt-independence可知。
2. $i\pi$、$2i\pi$、$-1$、$1$这四个数都属于$\mathbb{Q}(\pi)$的代数数。因此它们中任意两个都不是代数无关的，没有这个条件的猜想是错误的。
3. 数 $\log\pi$是实数且不是 $0$，所以 $i\pi$和 $\log\pi$线性无关。$i\pi$、$\log\pi$、$-1$、$\pi$中的两个代数无关。因此 $\pi$和 $\log\pi$代数无关，特别地，$\log\pi$是超越数。
:::

## 练习题

::: solution exr:dlwt-cube-root
共轭根是$x^3 - 2$。由$\prod(x - \gamma) = x^3 - 2$得$\prod(1 + \gamma e) = 1 + e\sum\gamma + e^2(\gamma_1\gamma_2 + \gamma_1\gamma_3 + \gamma_2\gamma_3) + e^3\gamma_1\gamma_2\gamma_3$，其中$\gamma_1, \gamma_2, \gamma_3$是三个根。根的和与两两根之积的和是$0$，三根之积是$2$。因此结果为$1 + 2e^3$。
:::

::: solution exr:dlwt-log-two
设 $w = \log2$，所以 $w \neq 0$ 和 $e^w - 2e^0 = 0$。若 $w$ 是代数数，则指数 $w$ 和 $0$ 是不同的代数数，且系数 $1$ 和 $-2$ 非零。这与 @thm:dlwt-linear 相矛盾。
:::

::: solution exr:dlwt-arctan
设 $\alpha = \arctan2$。则 $\alpha \neq 0$ 和 $\tan\alpha = 2$。若 $\alpha$ 是代数数，则 $\tan\alpha$ 是超越数，由 @cor:dlwt-functions 可知，但 $2$ 不是。
:::

::: solution exr:dlwt-formal-product
六个项是 $[0] - [1] + [2]$ 和 $[1] - [2] + [3]$。指数为 $1$ 和 $2$ 的项相互抵消，乘积为 $[0] + [3]$。这是恒等式 $(1 + y)(1 - y + y^2) = 1 + y^3$，其中包含 $y = [1]$。
:::

::: solution exr:dlwt-pi-twice
如果$\pi$是代数的，那么$i\pi$和$-i\pi$也是代数的。首先，$e^{i\pi} + e^0 = 0$是一个具有不同幂次$i\pi$和$0$的关系式。其次，$\sin\pi = 0$得出$e^{i\pi} - e^{-i\pi} = 0$，这是一个具有不同幂次$i\pi$和$-i\pi$的关系式。每一项都与定理相矛盾。
:::

::: solution exr:dlwt-pairs
若$a + b\sqrt2 = 0$带有有理数$a$、$b$，则$a = b = 0$，因为$\sqrt2$是无理数。所以$1$和$\sqrt2$在$\mathbb{Q}$上线性无关，且@thm:dlwt-independence成立。这三个数不是代数无关的。最后一个数的平方是$e \cdot e^{\sqrt2}$，因此它们满足$x_3^2 - x_1x_2 = 0$。
:::

::: solution exr:dlwt-arc-end
另一端是$(\cos s, \sin s)$，或若弧段沿负方向则为$(\cos s, -\sin s)$。由于$s \neq 0$是代数的，$\cos s$和$\sin s$是超越的，依据@cor:dlwt-functions。此处允许存在$s > 2\pi$，因为该论据未对$s$设定上界。
:::

::: solution exr:dlwt-hyperbolic
$\sinh\alpha$和$\cosh\alpha$是$\frac12([\alpha] - [-\alpha])$与$\frac12([\alpha] + [-\alpha])$的值。由于$\alpha \neq -\alpha$，这些形式和具有非零指数，其值由@prop:dlwt-decide可知是超越数。特别地$\cosh\alpha \neq 0$，因此$\tanh\alpha$被定义。若$\beta = \tanh\alpha$是代数数，则$(1 - \beta)e^\alpha - (1 + \beta)e^{-\alpha} = 0$。系数之差为$(1 - \beta) - (-(1 + \beta)) = 2$，所以二者不同时为零。这与@thm:dlwt-linear相矛盾。
:::

::: solution exr:dlwt-tan-fixed
设$x \neq 0$为一个解。若$x$是代数数，则$\tan x$是超越数，由@cor:dlwt-functions可知。但$\tan x = x$是代数数，矛盾。
:::

::: solution exr:dlwt-order-products
对于实数$r > 0$，数值$\operatorname{Re}(rz) = r\operatorname{Re}z$和$\operatorname{Im}(rz) = r\operatorname{Im}z$保持所有比较关系。对于第二个命题，将$-z - w$加到$z \prec w$的两边，并使用@lem:dlwt-order的第2部分。

恰好是实数$u > 0$具有这一性质。假设$u$具有这一性质。由$0 \prec i$可得$0 \prec ui$，而由$-ni \prec 1$对每一个整数$n$可得$-nui \prec u$。写出$u = a + bi$。则$ui = -b + ai$。第一个条件说明$b < 0$，即$b = 0$和$a > 0$。第二个条件说明对每一个整数$n$都有$nb \leq a$，所以$b = 0$。因此$u = a > 0$。
:::

::: solution exr:dlwt-pair-three
这里 $f_1(x) = (x - \sqrt2)^2(x + \sqrt2)^3$。 用 $a = 2\sqrt2$ 我们得到
$$ f_1(\sqrt2 + y) = y^2(a + y)^3 = a^3y^2 + 3a^2y^3 + 3ay^4 + y^5, \qquad f_1(-\sqrt2 + y) = y^3(y - a)^2 = a^2y^3 - 2ay^4 + y^5 . $$
如$a^2 = 8$和$a^3 = 16\sqrt2$，这给出
$$ F_1(\sqrt2) = 2 \cdot 16\sqrt2 + 6 \cdot 24 + 24 \cdot 6\sqrt2 + 120 = 264 + 176\sqrt2, \qquad F_1(-\sqrt2) = 48 - 96\sqrt2 + 120 = 168 - 96\sqrt2 . $$
所以 $J_1 = -(432 + 80\sqrt2)$ 和 $J_2 = -(432 - 80\sqrt2)$。积是 $N = 432^2 - 2 \cdot 80^2 = 173824$，且 $N/(2!)^2 = 43456 = 3 \cdot 14485 + 1$。另一边 $D_1 = 2\sqrt2$ 和 $D_2 = -2\sqrt2$，因此 $D = -8$、$b = 1$ 和 $(-1)^2 \cdot (-8)^3 = -512 = 3 \cdot (-171) + 1$。两者都同余于 $1$ 模 $3$。
:::

::: solution exr:dlwt-omega
对于$x \leq 0$，左边至多为$0$。在$x > 0$上，函数$xe^x$是递增的，当趋近于$0$时极限为$0$，在$1$处取值为$e > 1$。因此恰有一个解，即$x = 0.5671\ldots$。若该解是代数的，则$xe^x - e^0 = 0$是一个具有不同幂次$x$和$0$且系数为非零代数数的关系式。这与@thm:dlwt-linear相矛盾。
:::

::: solution exr:dlwt-e-coefficients
对于$\sin\beta z$我们有$a_{2k+1} = (-1)^k\beta^{2k+1}$和$a_{2k} = 0$。如果$l\beta$是代数整数且$h \geq 1$至少为$\operatorname{house}(\beta)$，那么房屋数量至多为$h^n$，且$l^n$是直到索引$n$的公分母。两个条件均成立。

对于$\sum z^n$我们有$a_n = n!$。由于$n! \geq (n/e)^n$，当$n$足够大时，它大于$n^{n/2}$，因此条件2不成立。

对于$\sum z^n/(n!)^2$我们有$a_n = 1/n!$。条件2成立。但如果$da_n = d/n!$是整数，则$d \geq n!$，且当$n$足够大时，这大于$n^{n/2}$。所以条件3不成立。
:::

::: solution exr:dlwt-log-independent
若$a\log2 + b\log3 = 0$具有有理数$a$、$b$，乘以一个公分母。则$2^a3^b = 1$变为整数，因此$a = b = 0$可通过唯一分解定理得出。所以$z_1 = \log2$与$z_2 = \log3$在$\mathbb{Q}$上线性无关。根据猜想，$\log2$、$\log3$、$2$、$3$中任意两个代数无关，这些必为$\log2$与$\log3$。
:::

::: solution exr:dlwt-polynomial-value
用代数$p_j$写出$P(\alpha, y) = \sum_jp_jy^j$，且不全为零。则$P(\alpha, e^\alpha)$是形式和$A = \sum_jp_j[j\alpha]$的值。指数$j\alpha$互不相同，因为$\alpha \neq 0$。所以$A \neq 0$，其值非零由@thm:dlwt-linear可知。

由@prop:dlwt-decide可知，该值是代数数当且仅当指数$0$出现，即对所有$j \geq 1$都有$p_j = 0$。因此，它正是当多项式$P(\alpha, y)$为常数时才是代数数。
:::

::: solution exr:dlwt-tower
取 $z_1 = 1$ 和 $z_2 = e$。它们在 $\mathbb{Q}$ 上线性无关，因为 $e$ 是无理数。$1$、$e$、$e$、$e^e$ 中有两个数代数无关，且所有数均属于 $\mathbb{Q}(e, e^e)$。所以 $e$ 和 $e^e$ 代数无关。

现在考虑 $z_1 = 1$、$z_2 = e$、$z_3 = e^e$。它们之间的有理系数线性关系是 $e$ 与 $e^e$ 之间的多项式关系。由第一部分可知该关系为零，因此它们线性无关。$1$、$e$、$e^e$、$e$、$e^e$、$e^{e^e}$ 中有三个数代数无关，且这些数都属于由 $e$、$e^e$ 和 $e^{e^e}$ 生成的域。因此这三个数代数无关。
:::

::: solution exr:dlwt-linear-form
设$\eta = a_0 + a_1e + a_2e^2$。我们可以假设$a_0 \neq 0$。若$a_0 = 0$，则$\lvert\eta\rvert \geq \lvert\eta\rvert/e = \lvert a_1 + a_2e\rvert$，若再满足$a_1 = 0$，则$\lvert\eta\rvert \geq e^2$。因此，只要能给出首项系数不为$0$的型的一个界，就能得到所有型的界。

*分数。* 设$p > 2$是一个素数，且$p \nmid a_0$，设$Q$、$P_1$、$P_2$是@prop:dliu-hermite-fractions中对应于$m = 2$和$s = p$的整数。则
$$ Q\eta = (a_0Q + a_1P_1 + a_2P_2) + a_1(Qe - P_1) + a_2(Qe^2 - P_2) . $$
第一个括号中的数是整数。模$p$时它是$a_0Q \equiv a_02^p \not\equiv 0$。所以它的绝对值至少为$1$。由命题第3部分，其余部分至多为
$$ H(e + 2e^2)\frac{2^{3p-1}}{(p-1)!} \leq \frac{9H \cdot 8^p}{(p-1)!} , $$
因为 $e + 2e^2 < 18$。假设 $18H \cdot 8^p \leq (p-1)!$。那么其余部分至多为 $\frac12$，且 $\lvert\eta\rvert \geq 1/(2\lvert Q\rvert)$。

$Q$的大小。多项式$x^{p-1}(x-1)^p(x-2)^p$的次数为$3p - 1$，其系数绝对值之和至多为$2^p3^p$。因此$\lvert Q\rvert \leq \lvert F(0)\rvert \leq (3p)!\,6^p \leq (3p)^{3p}6^p$。

*$p$的选择。* 在$X = \max(\log H, 200)$下。由$(p-1)! \geq \frac1p(p/e)^p$可知，$18H \cdot 8^p \leq (p-1)!$可由下式得到：
$$ p(\log p - 1 - \log8) \geq \log H + \log(18p) . $$
当$p \geq X$时，有$\log p > 5.29$和$1 + \log8 < 3.08$。所以左边至少为$2.2p$。又有$\log(18p) \leq p$和$\log H \leq p$，因此不等式成立。我们需要一个不整除$a_0$的素数$p > X$。整除$a_0$的不同素数之积至多为$H$，所以它们的对数之和至多为$\log H \leq X$。依据@thm:cheb-bounds，不超过$n$且满足$c_1 > 0$的素数至少有$c_1n/\log n$个。若$n$足够大，则其中至少一半大于$\sqrt n$，这些素数的对数之和至少为$\frac14c_1n$。由@prop:cheb-primorial知，不超过$X$的素数的对数之和至多为$X\log4$。因此存在绝对常数$c_2$，使$(X, c_2X]$中的素数的对数之和大于$X$。它们并非都整除$a_0$。取这样一个素数$p$。

*界值。* 我们有 $p \leq c_2X$，所以 $\log(2\lvert Q\rvert) \leq 3p\log(3p) + p\log6 + \log2 \leq c_3X\log X$。$X\log X$与$\log H \cdot \log\log H$的商在 $H \geq 3$时有界，因为 $\log\log 3 > 0$。所以
$$ \lvert\eta\rvert \geq \frac{1}{2\lvert Q\rvert} \geq e^{-c\log H\log\log H} = H^{-c\log\log H} . $$
所有常数都可以算出来。波普肯证明了更好的界，其中指数在$H \to \infty$时保持有界[@popken1929]。
:::

::: solution exr:dlwt-lean
第一个断言是关于单项式乘积的引理。第二个断言需要一个实例：Mathlib 已知$\mathbb{Q}$上的向量空间具有“两个指数之和只被取到一次”的性质。@lem:dlwt-no-zero-divisors借助顺序证明了这一点。

```lean
import Mathlib.Algebra.Group.UniqueProds.VectorSpace
import Mathlib.Algebra.MonoidAlgebra.NoZeroDivisors
import Mathlib.Analysis.Complex.Basic

open AddMonoidAlgebra in
example (z w : ℂ) :
    (single z 1 * single w 1 : AddMonoidAlgebra ℂ ℂ) = single (z + w) 1 := by
  rw [single_mul_single, one_mul]

example (a b : AddMonoidAlgebra ℂ ℂ) (ha : a ≠ 0) (hb : b ≠ 0) :
    a * b ≠ 0 :=
  mul_ne_zero ha hb
```
:::
