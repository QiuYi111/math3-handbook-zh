---
title: 幂级数与收敛半径
---

三个级数展示了可能的行为。几何级数$\sum x^n$恰好当$|x| < 1$时收敛。级数$\sum x^n/n!$对每个$x$都收敛，由比值判别法可得：两项之比为$|x|/(n + 1) \to 0$。级数$\sum n!\, x^n$只在$x = 0$处收敛：当$x \ne 0$时，这个比值为$(n + 1)|x| \to \infty$。每个收敛集都是关于 0 对称的区间，端点除外。本节证明这总是成立。

::: definition def:power-series (幂级数)
设$c_0, c_1, c_2, \dots$为实数，并设$a \in \mathbb{R}$。以$c_n$为系数、以$a$为中心的**幂级数**是这样的级数：
$$ \sum_{n=0}^\infty c_n (x - a)^n = c_0 + c_1 (x - a) + c_2 (x - a)^2 + \cdots , $$
其中$x \in \mathbb{R}$，并且在$x = a$处也取$(x - a)^0 = 1$。其和$f(x)$在级数收敛的每个$x$处有定义。
:::

幂级数在其中心收敛，和为$c_0$。代入$y = x - a$可把中心移到 0，所以我们在$a = 0$时叙述这些定理。多项式是只有有限个系数$\ne 0$的幂级数。

::: example ex:ps-series-examples (幂级数)
1. 几何级数$\sum_{n=0}^\infty x^n$有$c_n = 1$，当$|x| < 1$时其和为$1/(1 - x)$。
2. 级数$\sum_{n=0}^\infty (-1)^n x^{2n}$具有$c_{2n} = (-1)^n$和$c_{2n+1} = 0$，见@fig:ps-opening。
3. 级数$\sum_{n=0}^\infty (x - 2)^n / 3^n$的中心是 2。它是关于$(x - 2)/3$的几何级数，所以恰好当$|x - 2| < 3$时收敛，即在$(-1, 5)$上收敛。
:::

函数级数$\sum_{n=1}^\infty 1/(1 + x^2)^n$不是幂级数。它是关于$1/(1 + x^2)$的几何级数，所以恰好当$x \ne 0$时收敛，而这个集合不是区间。下一个引理说明幂级数不会出现这种情况。

::: lemma lem:ps-domination (一点处收敛)
若$\sum c_n x_0^n$收敛，则对每个满足$|x| < |x_0|$的$x$，$\sum c_n x^n$都绝对收敛。
:::

::: proof
由@prop:ser-terms-to-zero，项$c_n x_0^n$趋于 0，所以它们有界：对一切$n$，$|c_n x_0^n| \le B$成立。令$|x| < |x_0|$，并设$q = |x|/|x_0| < 1$。于是
$$ |c_n x^n| = |c_n x_0^n| \, q^n \le B q^n . $$
几何级数$\sum B q^n$收敛，所以由@thm:comparison-test，$\sum |c_n x^n|$收敛。
:::

::: lean lem:ps-domination
:::

所以，级数在一点收敛，就在所有更靠近 0 的点收敛，边界只由一个数决定。

::: definition def:radius-of-convergence (收敛半径)
$\sum c_n x^n$的**收敛半径**是
$$ R = \sup \Bigl\{ |x| : \sum c_n x^n \text{ converges} \Bigr\} , $$
当这个集合无上界时，取$R = \infty$。这个集合从不空，因为 0 在集合中，所以$0 \le R \le \infty$。
:::

::: proposition prop:ps-radius (半径之内与半径之外)
设$R$为$\sum c_n x^n$的收敛半径。该级数在$|x| < R$处绝对收敛，在$|x| > R$处发散。
:::

::: proof
设 $|x| < R$。由 @prop:reals-sup-approx，或因为当 $R = \infty$时集合无界，存在收敛点 $x_0$，且满足 $|x_0| > |x|$。由 @lem:ps-domination可知，级数在 $x$处绝对收敛。设 $|x| > R$。若级数在 $x$处收敛，则 $|x|$将位于定义集内，且 $|x| \le R$。因此它发散。
:::

这个命题没有说明两点$x = \pm R$处的情况。因此当$0 < R < \infty$时，收敛集是区间$(-R, R)$、$[-R, R)$、$(-R, R]$、$[-R, R]$之一。这个集合称为**收敛区间**。当$R = 0$时它是$\{0\}$，当$R = \infty$时它是$\mathbb{R}$。四种情形都已出现，只需取$R = 1$，如@fig:ps-radius所示。

::: figure fig:ps-radius {fig=n1-radius width=1}
四个半径为 1 的幂级数的收敛区间。在$(-1, 1)$内，每个级数都绝对收敛；在$[-1, 1]$外，每个级数都发散。在端点处出现四种情形：实心点表示收敛，空心点表示发散。
:::

::: example ex:ps-ends (两端的情况有四种。)
由下面的@prop:ps-ratio-radius可知，下面每个级数都有$R = 1$。

1. $\sum x^n$：在$x = \pm 1$处，各项不趋于0。该区间为$(-1, 1)$。
2. $\sum x^n/n$：在$x = 1$处，它是调和级数，发散（@prop:harmonic-diverges）。在$x = -1$处，它由@thm:alternating-series-test收敛。收敛区间是$[-1, 1)$。
3. $\sum (-1)^{n+1} x^n/n$：同一个级数，但用$-x$代替$x$。区间为$(-1, 1]$。
4. $\sum x^n/n^2$：当$x = \pm 1$时，绝对值级数是$\sum 1/n^2$，由@prop:p-series可知它收敛。区间为$[-1, 1]$。
:::

在大多数例子中，比值判别法给出半径。

::: proposition prop:ps-ratio-radius (比值公式)
设对所有$n$都有$c_n \ne 0$，并设$|c_{n+1}|/|c_n| \to L$，其中$L$是$\ge 0$或$\infty$的数。则$R = 1/L$，其中$1/0 = \infty$、$1/\infty = 0$。
:::

::: proof
对于$x \ne 0$，置$a_n = |c_n x^n| > 0$。则$a_{n+1}/a_n \to L|x|$。若$L|x| < 1$，则由@thm:ratio-test，$\sum a_n$收敛。若$L|x| > 1$，则从某一项起$a_{n+1} > a_n$成立，所以通项不趋于 0，于是由@prop:ser-terms-to-zero，级数发散。因此$R = 1/L$。
:::

当无穷多个系数为 0 时，比值公式失效，如$\sum (-1)^n x^{2n}$。第 3 章的根值判别法采用上极限，总是有效；当$(b_n)$无上界时，取$\limsup b_n = \infty$。

::: theorem thm:cauchy-hadamard (柯西–阿达马公式)
设$\rho = \limsup_{n \to \infty} \sqrt[n]{|c_n|}$，它是$\ge 0$或$\infty$的数。则$\sum c_n x^n$的收敛半径是
$$ R = \frac{1}{\rho} , \qquad\text{with } \frac10 = \infty \text{ and } \frac{1}{\infty} = 0 . $$ {#eq:ps-cauchy-hadamard}
:::

::: proof
固定$x \ne 0$，并置$b_n = \sqrt[n]{|c_n x^n|} = |x| \sqrt[n]{|c_n|}$。把一个数列乘上常数$|x| > 0$，就把它的上极限乘上$|x|$，所以$\limsup b_n = \rho |x|$，即使二者都是$\infty$也成立。

设 $\rho |x| < 1$，选取 $q$ 满足 $\rho |x| < q < 1$。由 @prop:limsup-characterization 的条件 1 知，存在 $N$，使得 $b_n < q$ 对 $n \ge N$ 成立，即 $|c_n x^n| < q^n$。级数 $\sum |c_n x^n|$ 由与 $\sum q^n$ 的比较收敛（@thm:comparison-test）。

设 $\rho |x| > 1$。若 $\rho < \infty$，由条件 2 中的 @prop:limsup-characterization，取 $\varepsilon = \rho |x| - 1$，可得 $b_n > 1$ 对无穷多个 $n$ 成立。若 $\rho = \infty$，数列 $(b_n)$ 无上界，同样可得 $b_n > 1$ 对无穷多个 $n$ 成立。对于这些 $n$，有 $|c_n x^n| > 1$，因此项不趋于 0，级数由 @prop:ser-terms-to-zero 发散。

级数在 $|x| < 1/\rho$ 时收敛，在 $|x| > 1/\rho$ 时发散。由 @def:radius-of-convergence 得 $R = 1/\rho$。
:::

当比值的极限 $L$ 满足 $0 < L < \infty$ 时，根 $\sqrt[n]{|c_n|}$ 也趋于 $L$（@exr:ser-root-stronger），因此两个公式一致。

::: example ex:ps-gap-series (带有空缺的级数)
求$\sum_{n=0}^\infty 2^n x^{2n} = 1 + 2x^2 + 4x^4 + \cdots$的半径。

系数是$c_{2n} = 2^n$和$c_{2n+1} = 0$，因此比值公式不适用。根在偶数位为$\sqrt[2n]{2^n} = \sqrt 2$，在奇数位为0。其上极限是$\rho = \sqrt 2$，所以$R = 1/\sqrt 2 \approx 0.7071$由@thm:cauchy-hadamard得出。作为验证，该级数在$2x^2$中是几何级数，两端均发散。
:::

::: pitfall pit:ps-ends
半径并不说明端点的情况。在$x = R$处使用比值判别法得到比值为1，无法判断，因此采用第4章中的判别法，如@ex:ps-ends所示。另一个错误是中心点：对于$\sum c_n (x - a)^n$，端点是$a - R$和$a + R$。
:::

::: check chk:ps-radius
1. 求$\sum_{n=0}^\infty n^2 x^n / 3^n$的半径。
2. 求级数 $\sum_{n=1}^\infty (x - 2)^n / (n \, 2^n)$ 的收敛区间。
3. 一个幂级数$\sum c_n x^n$能在$x = 3$处收敛，在$x = -2$处发散吗？
:::
