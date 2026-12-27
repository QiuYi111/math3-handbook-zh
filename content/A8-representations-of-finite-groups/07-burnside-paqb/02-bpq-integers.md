---
title: 代数整数
---

数$i$、$\sqrt 2$和$\omega = e^{2\pi i/3}$不是整数，但都是首项系数为$1$的整系数多项式的根：$x^2 + 1$、$x^2 - 2$和$x^2 + x + 1$。数$\frac12$是$2x - 1$的根，却不是任何这种多项式的根。本节说明第一类数构成一个环，该环包含每个特征值，且其中有理数就是整数。

## 定义与实例

::: definition def:bpq-algebraic-integer (代数整数)
复数$\alpha$称为**代数整数**，如果对某个首一多项式$f = x^n + a_{n-1}x^{n-1} + \dots + a_0$有$f(\alpha) = 0$，其中$n \ge 1$且$a_0, \dots, a_{n-1} \in \mathbb{Z}$。
:::

::: lean def:bpq-algebraic-integer
:::

每个整数$m$都是代数整数，是$x - m$的根。每个满足$\varepsilon^n = 1$的单位根$\varepsilon$都是代数整数，是$x^n - 1$的根。黄金比$\varphi = \frac{1 + \sqrt 5}{2}$也是代数整数，是$x^2 - x - 1$的根。每个代数整数都是代数数，但并非每个代数数都是代数整数。

对$\alpha \in \mathbb{C}$，令$\mathbb{Z}[\alpha]$为满足$f(\alpha)$且$f \in \mathbb{Z}[x]$的数组成的集合。它是$\mathbb{C}$中包含$\alpha$的最小子环。由于$\omega^2 = -1 - \omega$，$\omega$的每个幂都可写成$a + b\omega$，其中$a, b \in \mathbb{Z}$。所以$\mathbb{Z}[\omega]$就是这些数的集合，是平面中的一个格（@fig:bpq-lattice）。两个格点的乘积仍是格点。例如，
$$ (2 + \omega)(1 - \omega) = 2 - \omega - \omega^2 = 3 . $$

::: figure fig:bpq-lattice {fig=a8-bpq-lattice width=0.8}
环$\mathbb{Z}[\omega]$，其中$\omega = e^{2\pi i/3}$，可看作点$a + b\omega$构成的格，其中$a, b \in \mathbb{Z}$。点$2 + \omega$与点$1 - \omega$的乘积是$3$。作为$\mathbb{Z}$-模，该环的基为$1, \omega$。
:::

## 用模来检验

格$\mathbb{Z}[\omega]$作为$\mathbb{Z}$-模由两个数$1$和$\omega$生成。这种有限生成性就是代数整数的检验。对$\frac12$不成立，因为幂$2^{-k}$的分母越来越大。

::: proposition prop:bpq-module-criterion (模检验)
对于$\alpha \in \mathbb{C}$以下条件是等价的。

1. $\alpha$是一个代数整数。
2. $\mathbb{Z}[\alpha]$是有限生成的$\mathbb{Z}$-模。
3. 存在$\mathbb{Z}$-子模$M$，它是$\mathbb{C}$的子模，有限生成，且满足$1 \in M$和$\alpha M \subseteq M$。
:::

::: proof
(1) 推出 (2)。设$\alpha^n = -(a_{n-1}\alpha^{n-1} + \dots + a_0)$，其中$a_i$为整数。那么对$k \ge n$，每个幂$\alpha^k$都是较低次幂的整系数线性组合。对$k$归纳，每个$\alpha^k$都在$\mathbb{Z}$-张成的$1, \alpha, \dots, \alpha^{n-1}$的线性组合中，$\mathbb{Z}[\alpha]$也一样。

(2) 推出 (3)。取 $M = \mathbb{Z}[\alpha]$。

(3) 推出 (2)。设$m_1, \dots, m_r$生成$M$，设$\pi: \mathbb{Z}^r \to M$把$(c_i)$映到$\sum_i c_im_i$。由于$1 \in M$和$\alpha M \subseteq M$，$\alpha$的每个幂都在$M$中，所以$\mathbb{Z}[\alpha] \subseteq M$。原像$N = \pi^{-1}(\mathbb{Z}[\alpha])$是$\mathbb{Z}^r$的子模。由A4与@thm:snf-submodule-free，因为$\mathbb{Z}$是主理想整环，它是有限秩自由模。$N$的一组基的像生成$\pi(N) = \mathbb{Z}[\alpha]$。

由（2）推出（1）。设 $f_1(\alpha), \dots, f_s(\alpha)$ 生成 $\mathbb{Z}[\alpha]$，其中 $f_i \in \mathbb{Z}[x]$。取 $K$ 大于每个 $f_i$ 的次数。于是 $\alpha^K = \sum_i c_if_i(\alpha)$，其中 $c_i$ 都是整数。因此 $\alpha$ 是 $x^K - \sum_i c_if_i$ 的根，而这个多项式是整系数首一多项式。
:::

::: lean prop:bpq-module-criterion
:::

## 和与积

::: theorem thm:bpq-ring (代数整数构成一个环)
如果$\alpha$和$\beta$是代数整数，那么$\alpha + \beta$、$\alpha\beta$和$-\alpha$也是代数整数。因此，代数整数构成$\mathbb{C}$的一个子环。
:::

::: proof
设$\alpha$和$\beta$是$\mathbb{Z}[x]$中首一多项式的根，次数分别为$n$和$m$。设$M$为$nm$个数$\alpha^i\beta^j$在$\mathbb{Z}$上的线性张成空间，其中$0 \le i < n$，$0 \le j < m$。则$1 \in M$成立。如同@prop:bpq-module-criterion的证明中一样，$\alpha^n$是$1, \dots, \alpha^{n-1}$的整数线性组合，因此$\alpha M \subseteq M$成立。同样地，$\beta M \subseteq M$也成立。所以$(\alpha + \beta)M \subseteq M$和$\alpha\beta M \subseteq M$成立，且@prop:bpq-module-criterion的第3部分适用于$\alpha + \beta$和$\alpha\beta$。最后，若$\alpha$是$f$的根，则$-\alpha$是$(-1)^nf(-x)$的根。
:::

::: lean thm:bpq-ring
:::

这个证明没有给出多项式。对于$\sqrt 2 + \sqrt 3$，平方两次得到$(x^2 - 5)^2 = 24$，因此它是$x^4 - 10x^2 + 1$的根。

## 有理代数整数

::: proposition prop:bpq-rational (有理代数整数)
设$\alpha$为一个代数整数。

1. 以$m(\alpha) = 0$为根的最低次首一多项式$m \in \mathbb{Q}[x]$具有整数系数。
2. 如果$\alpha$是有理数，则$\alpha \in \mathbb{Z}$。
:::

::: proof
1. 设$f \in \mathbb{Z}[x]$为首一多项式，且$f(\alpha) = 0$。则$m$在$\mathbb{Q}[x]$中整除$f$，记为$f = mh$，其中$h$是首一多项式。选取正有理数$c$和$d$，使得$cm$与$dh$属于$\mathbb{Z}[x]$，且是原始的，即它们的系数没有公共素因数。由高斯引理（A4，@thm:pring-gauss-lemma），$cd\,f = (cm)(dh)$是原始的。将$cd = u/v$写成最简分数。则$v$整除$uf$的每个系数，从而整除$u$，因为$f$是首一多项式。所以$v = 1$，又因为$uf$是原始的，故$u = 1$。现在$cd = 1$，且$c$与$d$分别为$cm$和$dh$的首项系数，是正整数。所以$c = 1$且$m = cm \in \mathbb{Z}[x]$。
2. 对于有理数$\alpha$，$m = x - \alpha$。由第1部分得$\alpha \in \mathbb{Z}$。
:::

::: lean prop:bpq-rational
:::

因此，若是首一整系数多项式的根，则这个有理数是整数，而$\frac12$不是代数整数。

## 特征标值

::: proposition prop:bpq-character-values (特征标值是代数整数)
设$\chi$是$G$的特征标。每个值$\chi(g)$都是代数整数。若$\chi(g)$是有理数，则它是整数。
:::

::: proof
由@prop:chor-basic的第2部分，$\chi(g)$是单位根之和。每个单位根都是代数整数，由@thm:bpq-ring，其和也是代数整数。第二个结论是@prop:bpq-rational的第2部分。
:::

::: lean prop:bpq-character-values
:::

$A_5$（@thm:ctab-a5）的次数为$3$的特征$\varphi$的值是一个非有理数的代数整数。次数为$2$的特征在阶为$5$的元素处的取值是$\varepsilon_1 + \varepsilon_2$，即两个五次单位根之和。@fig:bpq-sums给出了$15$种可能的值。它们的模分别为$2$、$\varphi$和$\varphi - 1$。

::: figure fig:bpq-sums {fig=a8-bpq-sums width=0.7}
$15$是$\zeta^a + \zeta^b$的和，其中$0 \le a \le b \le 4$、$\zeta = e^{2\pi i/5}$，以及单位圆。五个数$2\zeta^a$位于半径为$2$的圆上。五个和$\zeta^a + \zeta^{a+1}$位于半径为$\varphi \approx 1.618$的圆上，五个和$\zeta^a + \zeta^{a+2}$位于半径为$\varphi - 1 \approx 0.618$的圆上。所有$15$都是代数整数。
:::

::: check chk:bpq-integers
1. 求一个以 $\sqrt 2 + i$ 为根的首一多项式，系数在 $\mathbb{Z}[x]$ 中。
2. $\frac{3 + \sqrt 5}{2}$是代数整数吗？$\frac{1 + \sqrt 3}{2}$是代数整数吗？
3. 一个特征值$\chi(g)$满足$2\chi(g) = 3$。为什么这是不可能的？
:::
