---
title: 欧拉多项式
---

1772年，欧拉指出$x^2 - x + 41$在$x = 1, \dots, 40$时是一个质数@euler1772。当$n = x - 1$成立时，这在$n^2 + n + 41$中对$n = 0, \dots, 39$成立。一个多项式连续产生四十个质数（@fig:qfld-euler）需要一个解释。其原因是域的类数为$1$。

## 素数与主理想

$n^2 + n + q$的值是$n + \omega$在$\omega = (1 + \sqrt{1 - 4q})/2$时的范数。若直到某个上界的所有值都是素数，则小素数不整除任何范数，因此它们是不分裂的。没有小理想的域只有很少的类。

::: theorem thm:qfld-rabinowitsch (拉宾诺维茨) {lean="none: the criterion of Rabinowitsch needs class number one for the discriminant 1 minus 4q and the splitting of small primes, a long proof that Mathlib does not have"}
设$q \geq 2$为整数，且$d = 1 - 4q$为基本判别式。则对所有整数$0 \leq n \leq q - 2$，$n^2 + n + q$为质数当且仅当$h(d) = 1$。
:::

::: proof
对于$\omega = (1 + \sqrt d)/2$我们有$\operatorname{N}(x + y\omega) = x^2 + xy + qy^2$。

*设 $h(d) = 1$.* 假设对某些$0 \leq n \leq q - 2$，$v = n^2 + n + q$不是素数。则对$q > 1$有$1 < v \leq (q - 2)(q - 1) + q = q^2 - 2q + 2 < q^2$。所以$v$有一个素因子$p < q$。$n + \omega$与其共轭的乘积能被$p$整除，但两个因子都不能。所以$p\mathcal{O}_K$不是素理想，存在一个范数为$p$的理想。它是主理想，所以$p = x^2 + xy + qy^2$，其中$x, y$是整数，或$4p = (2x + y)^2 + (4q - 1)y^2$。这里$y \neq 0$，因为$p$不是平方数。故$4p \geq 4q - 1$，从而$p \geq q$。这是一个矛盾。

*设所有值均为素数。* 假设$h(d) > 1$。由@prop:idfn-class-bound，每个类都包含一个范数至多为$\sqrt{\lvert d \rvert/3}$的$\mathcal{O}_K$中的理想。所以某个范数至多为该界的素理想不是主理想。不分裂的素数是主理想，所以这个理想的范数是素数$p$，且由@prop:idfn-quadratic-ideals，它是$\mathbb{Z}p + \mathbb{Z}(b + \omega)$，其中$0 \leq b \leq p - 1$，$p \mid \operatorname{N}(b + \omega) = b^2 + b + q$。我们有
$$ p \leq \sqrt{\frac{4q - 1}{3}} < q, \qquad \text{since } 3q^2 - 4q + 1 = (3q - 1)(q - 1) > 0 . $$
所以$b \leq q - 2$，而$b^2 + b + q$由假设是素数。它能被$p$整除，所以它等于$p$。但$b^2 + b + q \geq q > p$。这是一个矛盾。
:::

对于$q = 2$，定理指出，数值$n = 0$给出素数$2$，以及$h(-7) = 1$。界$q - 2$是最优的，因为当$n = q - 1$时，其值为$q^2$。

::: figure fig:qfld-euler {fig=t2-qfld-euler width=0.9}
$n^2 + n + 41$在$0 \leq n \leq 45$时的值。实心点是素数，空心点不是素数。前两个是：$41^2$在$n = 40$处，$41 \cdot 43$在$n = 41$处。
:::

::: example ex:qfld-lucky (欧拉幸运数)
基本判别式$1 - 4q$与$q \geq 2$，类数为$1$，在范围$\lvert d \rvert < 10000$内的有$-7, -11, -19, -43, -67, -163$。它们给出$q = 2, 3, 5, 11, 17, 41$。对于$q = 41$，值$n^2 + n + 41$从$41$到$39 \cdot 40 + 41 = 1601$，所有$40$均为质数（@fig:qfld-euler）。对于$q = 7$，数值$1 - 4q = -27$不是基本判别式，且$n = 1$给出$9$。对于$q = 6$，我们有$h(-23) = 3$，且$n = 0$给出$6$。
:::

## 类数如何增长

是否存在更大的$q$，使$1 - 4q$是基本判别式，且$n^2 + n + q$对所有$0 \leq n \leq q - 2$都是素数？由该定理，这要求另一个类数为$1$的域。得到答案花了一个多世纪；我们只陈述，不加证明。

::: theorem thm:qfld-class-number-one (海因策、贝克、斯塔克) {lean="none: Mathlib does not have the theorem of Heegner, Baker and Stark"}
恰好有九个虚二次域的类数为$1$。它们的判别式是
$$ -3, \ -4, \ -7, \ -8, \ -11, \ -19, \ -43, \ -67, \ -163 . $$
:::

证明来自海格纳@heegner1952、贝克@baker1966和斯塔克@stark1967。@fig:qfld-class-numbers显示了$-1000 < d < 0$的类数。此范围内有$305$个基本判别式。最大类数是$36$，在$d = -959$处。定理中的九个域都在左边。有$18$个判别式的类数为$2$，
$$ \begin{gathered} -15, -20, -24, -35, -40, -51, -52, -88, -91, \\ -115, -123, -148, -187, -232, -235, -267, -403, -427 , \end{gathered} $$
并且一直到$-10000$都没有别的。

::: figure fig:qfld-class-numbers {fig=t2-qfld-class-numbers width=0.95}
$305$个基本判别式（$-1000 < d < 0$）的类数$h(d)$。较大的点是九个$h(d) = 1$的域和十八个$h(d) = 2$的域。这条曲线是$\sqrt{\lvert d \rvert}$。
:::

图示表明$h(d)$的增长如同$\sqrt{\lvert d \rvert}$，且有较大的跳跃。西格尔证明了一个这类结论[@siegel1935]。对于每个$\delta > 0$，存在常数$c > 0$，使得对所有基本$d < 0$有$h(d) > c\lvert d \rvert^{1/2 - \delta}$。所以每个类数只对应有限多个虚二次域。该证明无法计算$c$。

实二次域的情形不同。在$0 < d < 1000$的$302$个基本判别式中，有$176$个的类数为$1$。目前不知道类数为$1$的实二次域是否有无穷多个。差别的原因是单位$\varepsilon$可以很大。一个长周期会占用许多约化形式。

::: check chk:qfld-euler
1. 直接证明$n^2 + n + 17$在$0 \leq n \leq 15$时为素数。这对应哪个类数？
2. 证明$n^2 + n + 41$对无穷多个$n$能被$41$整除，且对任何$n$都不能被任何素数$p < 41$整除。
3. 对于$q = 11$，找出使得$n^2 + n + 11$再次为质数的最小$n > 9$。
:::
