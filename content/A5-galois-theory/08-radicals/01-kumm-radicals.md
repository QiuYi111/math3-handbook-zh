---
title: 通过根号求解
---

$x^2 + bx + c$的根是$(-b \pm \sqrt{b^2 - 4c})/2$。每个根都由系数通过四则运算和一次开平方得到。本节为三次方程找出同样形式的公式，并使“用根式表示”这一说法精确化。

## 卡尔丹公式

作代换$x = y - a/3$，把$x^3 + ax^2 + bx + c$化为关于$y$的不含二次项的三次方程。所以只需解缺二次项的三次方程$x^3 + px + q$。试设$x = u + v$。由于$(u + v)^3 = u^3 + v^3 + 3uv(u + v)$，
$$ x^3 + px + q = u^3 + v^3 + q + (3uv + p)(u + v) . $$
选择$u$和$v$，使$uv = -p/3$成立。这样最后一项就消去了，我们只需$u^3 + v^3 = -q$。于是，$u^3$和$v^3$的和是$-q$，积是$-p^3/27$。它们是二次方程$z^2 + qz - p^3/27$的两个根，该方程可用二次公式求解。

::: proposition prop:kumm-cardano (卡尔丹公式)
设$p, q \in \mathbb{C}$，且不全为0。选取$q^2/4 + p^3/27$的一个平方根$d$，满足$-q/2 + d \neq 0$，并选取$-q/2 + d$的一个立方根$u$。令$v = -p/(3u)$。则$x^3 + px + q$的根（含重数）为
$$ u + v, \qquad \omega u + \omega^2 v, \qquad \omega^2 u + \omega v . $$
:::

::: proof
可以这样选取$d$。如果$d = 0$且$-q/2 + d = 0$，那么$q = 0$且$p^3 = 27d^2 = 0$，与假设矛盾。如果$d \neq 0$，这两个值$-q/2 \pm d$不同，所以其中有一个不为0。

由于$(-q/2 + d)(-q/2 - d) = q^2/4 - d^2 = -p^3/27$，得到$v^3 = -p^3/(27u^3) = -q/2 - d$。因此有$u^3 + v^3 = -q$和$uv = -p/3$。接下来，利用$\omega^3 = 1$和$1 + \omega + \omega^2 = 0$展开右边，可证明该恒等式。
$$ a^3 + b^3 + c^3 - 3abc = (a + b + c)(a + \omega b + \omega^2 c)(a + \omega^2 b + \omega c) . $$
令$a = -x$，令$b = u$，令$c = v$。左边变为$-x^3 + u^3 + v^3 + 3uvx = -(x^3 + px + q)$，右边是$(-x + u + v)(-x + \omega u + \omega^2 v)(-x + \omega^2 u + \omega v)$。两边同时乘以$-1$，得到
$$ x^3 + px + q = (x - (u + v))(x - (\omega u + \omega^2 v))(x - (\omega^2 u + \omega v)) . $$
:::

::: lean prop:kumm-cardano
:::

@prop:kumm-cardano的三个表达式是**卡尔丹公式**。展开后，第一个根是
$$ x = \sqrt[3]{-\frac q2 + \sqrt{\frac{q^2}{4} + \frac{p^3}{27}}} + \sqrt[3]{-\frac q2 - \sqrt{\frac{q^2}{4} + \frac{p^3}{27}}} , $$
其中两个立方根的乘积必须是$-p/3$。下面的算法依照该命题。它由第一个立方根确定第二个立方根，正如证明中所做的那样。

::: algorithm alg:kumm-cardano (卡尔丹公式)
1. 设$d$是$q^2/4 + p^3/27$的一个平方根
2. 设$u$为$-q/2 + d$的立方根，若$u = 0$是$-q/2 - d$的立方根。
3. 如果$u \neq 0$，令$v \gets -p/(3u)$；否则令$v \gets 0$
4. 返回 $u + v$，$\omega u + \omega^2 v$，$\omega^2 u + \omega v$
:::

```go file=examples/A5/radicals/radicals.go region=cardano
d := cmplx.Sqrt(q*q/4 + p*p*p/27) // the square root in the formula
u := Cbrt(-q/2 + d)
if cmplx.Abs(u) < 1e-12 {
    u = Cbrt(-q/2 - d) // use the other sign when this cube root is 0
}
var v complex128
if u != 0 {
    v = -p / (3 * u) // choose v so that uv = -p/3
}
w := Omega
return [3]complex128{u + v, w*u + w*w*v, w*w*u + w*v}
```

::: example ex:kumm-bombelli (三个实根，经由复立方根求出)
取$x^3 - 15x - 4$，于是$p = -15$且$q = -4$。那么$q^2/4 + p^3/27 = 4 - 125 = -121$，且$d = 11i$。$2 + 11i$的一个立方根是$u = 2 + i$，因为
$$ (2 + i)^3 = 8 + 12i - 6 - i = 2 + 11i . $$
然后 $v = 15/(3(2 + i)) = 5/(2 + i) = 2 - i$，第一个根是 $u + v = 4$。由于 $v = \bar u$ 和 $\omega^2 = \bar\omega$，另外两个根是 $2\operatorname{Re}(\omega u) = -2 - \sqrt 3$ 和 $2\operatorname{Re}(\omega^2 u) = -2 + \sqrt 3$。
:::

三个根都是实数，但公式要经过复数$2 \pm 11i$才能求出它们。凡是三个实根互不相同的三次方程，这种情况都会出现：这时$q^2/4 + p^3/27 < 0$，正如@sec:kumm-cubic-quartic所示。三次方程不可约时，这种情形的旧称是“不可约情形”（casus irreducibilis）。@exr:kumm-casus证明了：在这种情况下，任何只用实根式表示的公式都避不开它。

::: pitfall pit:kumm-pair-roots (两个立方根必须正确配对)
写成公式的两个立方根各有三个值，因此共得到九个和，其中只有三个是根。对于$x^3 - 15x - 4$，和$(2 + i) + \omega(2 - i)$不是实数，所以它不是根。条件$uv = -p/3$选出正确的配对。
:::

## 根式扩张

根式公式一步一步求出答案。每一步都对已经构造出的元素取$n$次根。对于域$K \subseteq \mathbb{C}$上的$x^3 + px + q$，这些步骤依次为
$$ K \subseteq K(d) \subseteq K(d, \omega) \subseteq K(d, \omega, u) , $$
其中$d^2 \in K$、$\omega^3 = 1 \in K$、$u^3 = -q/2 + d \in K(d)$成立。这里$d$按@prop:kumm-cardano中的方式选取。因此，只要$p = q = 0$不成立，就有$u \neq 0$。当$u \neq 0$时，三次方程的三个根都在最后一个域中，因为$v = -p/(3u)$。当$p = q = 0$时，唯一的根是0。

::: definition def:kumm-radical-extension (根式扩张)
设$K$为特征为0的域。一个$K$上的**根塔**是若干域组成的链
$$ K = K_0 \subseteq K_1 \subseteq \dots \subseteq K_r $$
其中对每个$i$，都有$K_i = K_{i-1}(\alpha_i)$和$\alpha_i^{n_i} \in K_{i-1}$，且$n_i \geq 1$为某个整数。如果存在一个以$K$为底的根式塔，使$L = K_r$，则扩张$L/K$称为**根式扩张**。
:::

::: lean def:kumm-radical-extension
:::

例如，$\mathbb{Q}(\sqrt[3]{2}, \omega)$是$\mathbb{Q}$上的根式扩张，具有$\alpha_1 = \omega$、$n_1 = 3$、$\alpha_2 = \sqrt[3]{2}$和$n_2 = 3$。域$\mathbb{Q}(\sqrt{1 + \sqrt 2})$是根式域，具有$\alpha_1 = \sqrt 2$和$\alpha_2 = \sqrt{1 + \sqrt 2}$。根式扩张不必是正规的：$\mathbb{Q}(\sqrt[3]{2})$是$\mathbb{Q}$上的根式扩张但不是正规的。

我们可以把每个$n_i$都取为素数。如果$\alpha^{ab} \in K$，那么$\beta = \alpha^b$满足$\beta^a \in K$，且$\alpha^b = \beta \in K(\beta)$。因此，步骤$K \subseteq K(\alpha)$可拆成$K \subseteq K(\beta) \subseteq K(\beta, \alpha)$，指数分别为$a$和$b$。重复这一过程，就能把每个指数分解为它的素因数。

::: definition def:kumm-solvable-radicals (可以用根式求解)
设$K$是一个特征为0的域。多项式$f \in K[x]$在$K$上**可约根解**，当且仅当存在一个根式扩张$R/K$，以及一个多项式$f$在$K$上的分裂域$L$，满足$L \subseteq R$。
:::

::: lean def:kumm-solvable-radicals
:::

上面的根式塔表明，在$\mathbb{C}$的任一子域上，每个三次方程都可用根式求解。定义只要求根位于某个根式扩张中。分裂域本身不必是根式扩张，下一个易错点（pitfall）就会说明这一点。

::: pitfall pit:kumm-contained (可解并不意味着分裂域是根式扩张)
$x^3 - 3x + 1$的根是$a_k = 2\cos(2\pi k/9)$（$k = 1, 2, 4$），以及$a_1^2 - 2 = a_2$、$a_2^2 - 2 = a_4$。因此，分裂域是$L = \mathbb{Q}(a_1)$，它在$\mathbb{R}$中，次数为3。它包含在根式扩张$\mathbb{Q}(\omega, \zeta)$中，其中$\zeta = e^{2\pi i/9}$，$\zeta^3 = \omega$，因为$a_1 = \zeta + \zeta^{-1}$。但$L$不是$\mathbb{Q}$上的根式扩张。在以$L$为顶端的根式塔中，各步次数之积为3。所以有一级的次数为3，其余各级的次数为1。那一级是$\mathbb{Q} \subseteq \mathbb{Q}(\beta) = L$，其中$\beta^n \in \mathbb{Q}$。$\beta$的共轭根是$x^n - \beta^n$的根，所以形如$\eta\beta$，其中$\eta^n = 1$。它们都在$L \subseteq \mathbb{R}$中，因为$L$是分裂域。其中唯一的实数是$\pm\beta$。所以$\beta$至多有两个共轭，这与次数3矛盾。
:::

::: check chk:kumm-radicals
1. 用卡尔丹公式解$x^3 + 6x - 20$。证明$1 + \sqrt 3$是$10 + 6\sqrt 3$的立方根。
2. 写出一个以$\mathbb{Q}$为底、顶端包含$\sqrt{2} + \sqrt[3]{1 + \sqrt 5}$的根式塔。
3. $\mathbb{Q}(\sqrt 2, \sqrt 3)$是$\mathbb{Q}$的根式扩张吗？它是否是正常的？
:::
