---
title: 二次域的类数
---

对于二次域，公式变为整数运算。这里$K$是判别式为$d$、特征为$\chi_d$的二次域，且$w$、$h$是$w_K$、$h_K$。对于$d > 0$，设$\varepsilon > 1$为基本单位。

::: proposition prop:dzet-quadratic-factorization (两个因数) {lean="none: the proof uses the Euler product of the Dedekind zeta function, which Mathlib does not have"}
我们有 $\zeta_K(s) = \zeta(s)L(s, \chi_d)$ 对于 $\operatorname{Re} s > 1$。因此
$$ L(1, \chi_d) = \frac{2\pi h}{w\sqrt{\lvert d\rvert}} \quad (d < 0), \qquad L(1, \chi_d) = \frac{2h\log\varepsilon}{\sqrt d} \quad (d > 0) . $$ {#eq:dzet-l-one}
:::

@exr:dzet-quadratic要求证明第一个命题。第二个命题由它推出：$\zeta$在$1$处的留数是$1$，而$\zeta_K$的留数在@ex:dzet-residues中。所以@eq:dzet-imaginary对每个虚二次域都成立。@fig:dzet-l-values展示了其中三个级数，它们收敛很慢。我们现在用有限和来替换它们。

::: figure fig:dzet-l-values {fig=t2-dzet-l-values width=0.9}
$\sum\chi_d(m)/m$的$d = -4$、$-23$和$5$的部分和，以及值$\pi/4$、$3\pi/\sqrt{23}$和$2\log\varepsilon/\sqrt5$（虚线）。
:::

## 高斯和及其符号

我们将$\chi_d$推广到所有整数，周期为$\lvert d\rvert$。由@thm:qfld-character可知，对$d > 0$有$\chi_d(-a) = \chi_d(a)$，对$d < 0$有$\chi_d(-a) = -\chi_d(a)$。我们记作$e(x) = e^{2\pi ix}$。在本节中，$\sqrt d$是$d > 0$的正根，$\sqrt d = i\sqrt{\lvert d\rvert}$是$d < 0$的根。

::: theorem thm:dzet-gauss-sum (二次域的高斯和) {lean="none: the value of the Gauss sum of a fundamental discriminant needs the sign of the quadratic Gauss sum, which Mathlib does not have"}
设$d$为基本判别式。对所有整数$k$
$$ G_d(k) = \sum_{a=1}^{\lvert d\rvert}\chi_d(a)\,e\!\left(\frac{ak}{\lvert d\rvert}\right) = \chi_d(k)\sqrt d . $$
:::

T1 求出了这个和的平方，其中$\lvert d\rvert$是奇素数（@thm:rcp-gauss-sum-square）。平方看不出符号。对我们来说，符号决定了类数是否算出正值。我们的证明比较$\mathbb{Z}[\zeta_p]$中靠近$p$上方素理想的两个元素。

::: proof
从$k = 1$到互素$k$。若$\gcd(k, d) = 1$，则$ak$遍历所有具有$a$的类。因此$G_d(k) = \chi_d(k)G_d(1)$。

*乘积。* 设 $d = d_1d_2$ 为互素的基本判别式。每个模 $\lvert d\rvert$ 的类可表示为一对模 $\lvert d_1\rvert$ 的类 $a_1$ 和模 $\lvert d_2\rvert$ 的类 $a_2$ 的 $a_1\lvert d_2\rvert + a_2\lvert d_1\rvert$。由于 $\chi_d = \chi_{d_1}\chi_{d_2}$，我们得到
$$ G_d(k) = \eta\,G_{d_1}(k)G_{d_2}(k), \qquad \eta = \chi_{d_1}(\lvert d_2\rvert)\,\chi_{d_2}(\lvert d_1\rvert) . $$ {#eq:dzet-gauss-product}
我们断言：$\eta = -1$若$d_1$和$d_2$均为负数，否则$\eta = 1$。该断言在$d_1$和$d_2$上具有乘性。因此，只需检验素数判别式（@lem:qfld-prime-discriminants）。对于奇素数$p \neq q$，数$\eta = \left(\frac qp\right)\left(\frac pq\right)$在$-1$当且仅当$p \equiv q \equiv 3 \pmod 4$，由二次互反律可知。对于$p^*$和$-4$，$8$、$-8$时，分别为$\left(\frac{-1}{p}\right)$、$\left(\frac2p\right)\left(\frac2p\right) = 1$和$\left(\frac2p\right)\left(\frac{-2}{p}\right) = \left(\frac{-1}{p}\right)$。每种情形下该断言均成立。若$d_1$和$d_2$均为负数，则$\sqrt{d_1}\sqrt{d_2} = i^2\sqrt{d_1d_2} = -\sqrt d$。因此始终有$\eta\sqrt{d_1}\sqrt{d_2} = \sqrt d$，而关于$d_1$和$d_2$的定理给出了关于$d$的定理。接下来还需证明素数判别式情形下的结论。

*质数$2$。* 对于$d = -4$，我们有$G_d(1) = i - (-i) = 2i$。对于$d = 8$，$\chi_d$在$1, 3, 5, 7$处的值为$1, -1, -1, 1$，且为$G_d(1) = 4\cos\frac{\pi}{4} = 2\sqrt2$。对于$d = -8$，它们是$1, 1, -1, -1$，且为$G_d(1) = 4i\sin\frac{\pi}{4} = 2\sqrt2\,i$。设$k$为偶数。数$\lvert d\rvert/2$是$2$或$4$，且对奇数$a$有$\chi_d(a + \lvert d\rvert/2) = -\chi_d(a)$，而$e(ak/\lvert d\rvert)$保持不变。因此$G_d(k) = 0$。

*一个奇素数 $p$.* 设 $d = p^*$、$\zeta = e(1/p)$、$q = (p-1)/2$ 和 $g = G_d(1) = \sum_{a=1}^{p-1}\left(\frac ap\right)\zeta^a$。对于 $p \mid k$，和 $G_d(k)$ 等于 $\sum\left(\frac ap\right) = 0$。对于 $k = 1$，我们比较 $g$ 与积
$$ P = \prod_{j=1}^{q}(\zeta^{2j-1} - \zeta^{-(2j-1)}) . $$

$P$的值。因数在从$1$到$p - 2$的奇数$c$上是$\zeta^c - \zeta^{-c} = 2i\sin(2\pi c/p)$。某个因数的绝对值是$\lvert 1 - \zeta^{2c}\rvert = \lvert 1 - \zeta^{-2c}\rvert$，数字$\pm2c$遍历除$0$以外的所有类。因此$\lvert P\rvert^2 = \prod_{a=1}^{p-1}\lvert 1 - \zeta^a\rvert = p$。正弦在从$p/2$到$p$之间的奇数$c$上为负。对于$p = 4u + 1$和对于$p = 4u + 3$，存在$u$个这样的$c \leq p - 2$。所以$P/\lvert P\rvert$在第一种情况下是$i^{2u}(-1)^u = 1$，在第二种情况下是$i^{2u+1}(-1)^u = i$。因此$P = \sqrt{p^*}$。

*符号*。由@thm:rcp-gauss-sum-square$g^2 = p^* = P^2$，可知$g = P$或$g = -P$。设$\lambda = 1 - \zeta$。对$p \nmid a$，$1 - \zeta^a$和$\lambda$在$\mathbb{Z}[\zeta]$中互相整除，且$\prod_{a=1}^{p-1}(1 - \zeta^a) = p$。所以$(p) = (\lambda)^{2q}$（@lem:cyfd-lambda）。我们计算模$\lambda^{q+1}$，它整除$p$。欧拉准则给出$\left(\frac ap\right) \equiv a^q \pmod p$，且$\zeta^a = (1 - \lambda)^a = \sum_j\binom aj(-\lambda)^j$。所以
$$ q!\,g \equiv \sum_{j=0}^{q}(-\lambda)^j\sum_{a=1}^{p-1}q!\binom aja^q \pmod{\lambda^{q+1}} . $$
这里$q!\binom aj$是关于$a$的整系数多项式，次数为$j$。模$p$时，$a^i$对$1 \leq a \leq p - 1$的和，在$0 < i < p - 1$时等于$0$，在$i = p - 1$时等于$-1$。出现的指数至少为$q$，至多为$q + j$。所以只有$j = q$能给出结果，即项$a^{q}\cdot a^{q}$，于是$q!\,g \equiv -(-\lambda)^q$。

对于$P$我们有$\zeta^{c} - \zeta^{-c} = \zeta^{-c}((1 - \lambda)^{2c} - 1) \equiv -2c\lambda \pmod{\lambda^2}$。所以
$$ P \equiv (-\lambda)^q\prod_{j=1}^{q}(4j - 2) = (-\lambda)^q\,\frac{(2q)!}{q!} \pmod{\lambda^{q+1}} . $$
由威尔逊定理$(2q)! = (p-1)! \equiv -1$，所以$q!\,P \equiv -(-\lambda)^q$。因此$\lambda^{q+1}$整除$q!(g - P)$。若$g = -P$，则它整除$2q!\,P$，从而整除$P$，因为$2q!$与$p$互素。于是$\lambda^{2q+2}$整除$P^2 = p^*$。这是矛盾。所以$g = P$。
:::

## 类数的有限和

::: theorem thm:dzet-finite-formula (狄利克雷有限公式) {lean="none: the proof uses the factorization of the zeta function of a quadratic field and the Gauss sum of its character, and Mathlib has neither"}
设$d$为一个基本判别式。

1. 若$d < 0$，则$\displaystyle h = -\frac{w}{2\lvert d\rvert}\sum_{0 < a < \lvert d\rvert}a\,\chi_d(a)$。所以$\displaystyle h = -\frac{1}{\lvert d\rvert}\sum_{0 < a < \lvert d\rvert}a\,\chi_d(a)$对$d < -4$。
2. 如果 $d > 0$，那么 $\displaystyle h\log\varepsilon = -\frac12\sum_{0 < a < d}\chi_d(a)\log\sin\frac{\pi a}{d}$。
:::

::: proof
由@thm:dzet-gauss-sum$\chi_d(m)\sqrt d = \sum_a\chi_d(a)e(am/\lvert d\rvert)$。我们将$m$除，并对所有$m \geq 1$求和：
$$ \sqrt d\,L(1, \chi_d) = \sum_{0 < a < \lvert d\rvert}\chi_d(a)\sum_{m=1}^{\infty}\frac{e(am/\lvert d\rvert)}{m} = -\sum_{0 < a < \lvert d\rvert}\chi_d(a)\operatorname{Log}\bigl(1 - e(a/\lvert d\rvert)\bigr) . $$
内项级数收敛，因为$z = e(a/\lvert d\rvert) \neq 1$（N5，@ex:cps-boundary）。对$0 < t < 1$，有$\sum z^mt^m/m = -\operatorname{Log}(1 - tz)$。对实部和虚部分别用阿贝尔定理（N1，@thm:abel），可得到$t = 1$处的值，因为$\operatorname{Log}$在$1 - z$处连续。由$x = a/\lvert d\rvert$有$1 - e(x) = -2i\sin(\pi x)\,e^{\pi ix} = 2\sin(\pi x)\,e^{i(\pi x - \pi/2)}$，且$\pi x - \pi/2$介于$-\pi/2$和$\pi/2$之间。所以
$$ \operatorname{Log}(1 - e(x)) = \log 2 + \log\sin(\pi x) + i\left(\pi x - \frac{\pi}{2}\right) . $$
所有$\chi_d(a)$的和是$G_d(0) = 0$。因此常数$\log 2$和$-i\pi/2$被消去，且
$$ \sqrt d\,L(1, \chi_d) = -\sum_{0 < a < \lvert d\rvert}\chi_d(a)\log\sin\frac{\pi a}{\lvert d\rvert} - \frac{\pi i}{\lvert d\rvert}\sum_{0 < a < \lvert d\rvert}a\,\chi_d(a) . $$ {#eq:dzet-two-sums}
现在将$a$替换为$\lvert d\rvert - a$。正弦值不变。当$d < 0$时，特征改变符号，所以第一个和为$0$。由$\sqrt d = i\sqrt{\lvert d\rvert}$和@eq:dzet-l-one得到第一部分。当$d > 0$时，特征不变，所以$\sum a\chi_d(a) = \sum(d - a)\chi_d(a) = -\sum a\chi_d(a)$，第二个和为$0$。由@eq:dzet-l-one得到第二部分。
:::

::: example ex:dzet-minus-23 (域$\mathbb{Q}(\sqrt{-23})$最后一次出现)
由@ex:qfld-chi-23可知，满足$\chi_{-23}(a) = 1$的$a < 23$正是$1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18$，即模$23$的平方剩余。它们的和为$92$。从$1$到$22$的所有$a$之和为$253$，所以其余十一项之和为$161$。因此$h = -\frac{92 - 161}{23} = 3$。我们没有用到理想、型，也没有用到界（@fig:dzet-finite-sum）。
:::

::: figure fig:dzet-finite-sum {fig=t2-dzet-finite-sum width=0.9}
$a\chi_{-23}(a)$项对应$0 < a < 23$。轴上方的条形相加为$92$，下方的条形相加为$161$。差值是$3 \cdot 23$。
:::

::: example ex:dzet-real (两个实域)
1. 对于$d = 5$，在$1, 2, 3, 4$处$\chi_d$的值为$1, -1, -1, 1$。该公式给出
$$ h\log\varepsilon = \log\frac{\sin 72^\circ}{\sin 36^\circ} = \log(2\cos 36^\circ) = \log\frac{1 + \sqrt5}{2} . $$
由于$\varepsilon = (1 + \sqrt5)/2$，我们得到$h = 1$。
2. 对$d = 229$，$228$个对数的和为$h\log\varepsilon = 8.137\ldots$。基本单位为$\varepsilon = (15 + \sqrt{229})/2$，且$\log\varepsilon = 2.712\ldots$。所以$h = 3$。即使总和中的误差小于$1$，仍能得出这一结论，因为$h$是整数。
:::

::: algorithm alg:dzet-class-number (由有限公式求类数) {lean="none: the specification of the algorithm is the finite class number formula of Dirichlet, which Mathlib does not have"}
输入：基本判别式$d < 0$。输出：类数$h(d)$。

```go file=examples/T2/zeta/zeta.go region=classnumber
// ClassNumber returns the class number of the imaginary quadratic field of
// discriminant d, from the sum of a chi_d(a) for 0 < a < |d|.
func ClassNumber(d int64) int64 {
    w := int64(2)
    switch d {
    case -3:
        w = 6
    case -4:
        w = 4
    }
    sum := int64(0)
    for a := int64(1); a < -d; a++ {
        sum += a * int64(quadratic.Chi(d, a))
    }
    return -w * sum / (2 * -d) // the division is exact
}
```
:::

该算法约需$\lvert d\rvert$步，而@alg:qfld-class-number配以约化型则步数更少。所以它不是最好的计算方法，但能作为独立检验：对所有满足$-2000 < d < 0$的基本$d$，两者的结果都一致。该公式也能推出定理。对$d < -4$，它可以转化为
$$ h = \frac{1}{2 - \chi_d(2)}\sum_{0 < a < \lvert d\rvert/2}\chi_d(a) $$ {#eq:dzet-half-sum}
（@exr:dzet-half-sum）。由于$h > 0$，模素数$p \equiv 3 \pmod 4$（$p > 3$）的平方剩余中，超过一半落在$p/2$以下（@exr:dzet-residues）。该命题是初等的，但证明要用到$s = 1$处的极限。

::: check chk:dzet-quadratic
1. 由@thm:dzet-finite-formula计算$h(-15)$。
2. 检查 @thm:dzet-gauss-sum 是否符合 $d = -3$ 和 $k = 1, 2, 3$。
3. $L(1, \chi_8)$的值是多少？写出该级数中前四个非$0$的项。
:::
