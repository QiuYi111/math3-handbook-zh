---
title: 二次扭转
---

所有曲线$E_n$都有$j = 1728$，所以在$\mathbb{C}$上它们是同一条曲线（@thm:glaw-j-classifies）。在$\mathbb{Q}$上它们不同，差异在于$n$的平方根。本节将精确说明这一点，计算$E_n$在$\mathbb{F}_p$上的点数，并说明这些点数对秩的奇偶性所暗示的内容。

## 二次扭转

::: definition def:cnum-twist (二次扭转)
设$K$为域，且$2 \neq 0$，设$E : y^2 = x^3 + ax + b$为$K$上的椭圆曲线，且$d \in K^\times$。$E$被$d$的**二次扭转**是
$$ E^{(d)} : y^2 = x^3 + d^2a\,x + d^3b . $$
:::

它的判别式是$d^6$乘以$E$的判别式，因此$E^{(d)}$是一条椭圆曲线。从@eq:glaw-short-scaling的缩放关系可以得出三条事实。

- 在$K(\sqrt d)$上，代换$x = dX$、$y = d\sqrt{d}\,Y$把$E^{(d)}$变为$E$。所以$E^{(d)}$与$E$在$K(\sqrt d)$上同构，且$E^{(d)}$是第2章意义下的扭转。
- 对$k \in K^\times$，由$dk^2$得到的扭转在$K$上同构于由$d$得到的扭转（由$(x, y) \mapsto (k^2x, k^3y)$）。若$d$是平方，则$E^{(d)} \cong E$在$K$上成立。
- 映射$(x, y) \mapsto (dx, d^2y)$把曲线$dy^2 = x^3 + ax + b$映满$E^{(d)}$，因为$(d^2y)^2 = d^3 \cdot dy^2$。

对$E_1 : y^2 = x^3 - x$和$d = n$，扭转是$y^2 = x^3 - n^2x$。所以$E_n = E_1^{(n)}$，即同一条曲线对每个$n$作扭转。由第三条，$n$是同余数当且仅当曲线$ny^2 = x^3 - x$有满足$y \neq 0$的有理点。许多研究文献用这种形式表述问题。例如，$E_5$的点$(-4, 6)$对应$5y^2 = x^3 - x$的点$(-4/5, 6/25)$，确实$5 \cdot 36/625 = 36/125 = -64/125 + 4/5$。

## 计算扭转的点数

设$p$为一个奇素数，且满足$p \nmid n$。用$a_p(E) = p + 1 - \#E(\mathbb{F}_p)$表示弗罗贝尼乌斯的迹（@def:ecff-trace）。

::: proposition prop:cnum-twist-count ($E_n$在$\mathbb{F}_p$上的点)
设$p$为奇素数，且$p \nmid n$成立。则
$$ \#E_n(\mathbb{F}_p) = p + 1 - \left( \frac{n}{p} \right) a_p(E_1) . $$ {#eq:cnum-twist-count}
所以 $\#E_n(\mathbb{F}_p) = p + 1$ 如果 $p \equiv 3 \pmod 4$。如果 $p \equiv 1 \pmod 4$，则 $\#E_n(\mathbb{F}_p) = p + 1 - 2A\left(\frac{n}{p}\right)$，其中 $A$ 如 @thm:cmul-gaussian-count所述。
:::

::: proof
由@prop:ecff-legendre-count，
$$ \#E_n(\mathbb{F}_p) = p + 1 + \sum_{x \in \mathbb{F}_p} \left( \frac{x^3 - n^2x}{p} \right) . $$
由于$p \nmid n$，映射$u \mapsto nu$是$\mathbb{F}_p$的双射。设$x = nu$。则$x^3 - n^2x = n^3(u^3 - u)$，且由@prop:qres-multiplicative得$\left(\frac{n^3}{p}\right) = \left(\frac{n}{p}\right)$。因此和为$\left(\frac{n}{p}\right)$倍的$E_1$的和，即$-a_p(E_1)$。对于$p \equiv 3 \pmod 4$，由@prop:ecff-x3-minus-x得$a_p(E_1) = 0$。对于$p \equiv 1 \pmod 4$，由@thm:cmul-gaussian-count得$a_p(E_1) = 2A$。
:::

::: example ex:cnum-minus-one (用$-1$作扭转)
@prop:cnum-twist-count的证明对任意整数$n$（满足$p \nmid n$，负数也一样）都成立。由于对$E_1$有$b = 0$，用$d$作扭转得到的是$y^2 = x^3 - d^2x$，它只依赖于$d^2$。所以$E_{-1}$就是$E_1$本身。当$p \equiv 3 \pmod 4$时，$-1$不是模$p$的平方剩数（@thm:qres-supplements），而@eq:cnum-twist-count在$n = -1$的情形下就是$\#E_1(\mathbb{F}_p) = p + 1 + a_p(E_1)$。因此$a_p(E_1) = -a_p(E_1)$，从而$a_p(E_1) = 0$。这是对$p$在此情形下$\#E_1(\mathbb{F}_p) = p + 1$的第二个证明，也说明了点数的来源：这条曲线是自己的非平方扭转。
:::

取 $p = 13 = 3^2 + 2^2$。这里 $A = 3$，$B = 2$，因为 $3 + 2 \equiv 1 \pmod 4$，所以 $a_{13}(E_1) = 6$ 且 $\#E_1(\mathbb{F}_{13}) = 8$。模 13 的平方数是 1、3、4、9、10 和 12。因此 $\#E_n(\mathbb{F}_{13}) = 8$ 对于 $n \equiv 1, 3, 4, 9, 10, 12$，而 $\#E_n(\mathbb{F}_{13}) = 20$ 对于 $n \equiv 2, 5, 6, 7, 8, 11$（@fig:cnum-twist）。用机器对所有点计数，结果一致，对 $n = 1$ 到 $12$。

::: figure fig:cnum-twist {fig=t4-cnum-twist width=0.95}
$E_n$在$\mathbb{F}_{13}$上、当$n = 1, \dots, 12$时的点数，以条形图表示。模13为平方数的六个$n$有8个点，另外六个有20个点。虚线是$p + 1 = 14$，条形位于它下方或上方永远不超过$a_{13} = 6$。
:::

所以，$E_n$的迹等于$E_1$的迹乘以符号$\left(\frac{n}{p}\right)$。第12章从数$a_p$出发，构造曲线的L函数。$E_n$的L函数就是$E_1$的L函数，其系数乘以符号$\left(\frac{n}{p}\right)$。它在$s = 1$处的行为是本章其余部分的主题。

## 秩的奇偶性

椭圆曲线在$\mathbb{Q}$上的L函数满足一个函数方程，将$s$与$2 - s$关联起来，前面有一个符号$w(E) = \pm 1$，即第12章中的根数。若$w(E) = -1$成立，则L函数在$s = 1$处消失且阶为奇数。毕奇与斯温纳顿-戴尔猜想（也在第12章中陈述）预测，这种消失的阶就是秩。对于曲线$E_n$，符号有一个简单的公式。

::: theorem thm:cnum-parity (秩的奇偶性：命题)
设$n \geq 1$为无平方因子数，设$s$为第5章中$E_n$的塞尔默秩，因此$|S^{(2)}(E_n/\mathbb{Q})| = 2^{s + 2}$。

1. $E_n$的根数为：当$n \equiv 1, 2, 3 \pmod 8$时是$w(E_n) = +1$，当$n \equiv 5, 6, 7 \pmod 8$时是$w(E_n) = -1$。
2. 塞尔默秩$s$为奇数，当且仅当$n \equiv 5, 6, 7 \pmod 8$。
3. 若$E_n$的Ш有限，则$E_n$的秩$r$满足$r \equiv s \pmod 2$。因此$r$为奇数（特别地，为正），当且仅当$n \equiv 5, 6, 7 \pmod 8$。
:::

我们不证明这一点。第1部分是利用函数方程的计算［@koblitz1993，第II章；@tian2014，第1节］。第2部分见@heathbrown1994中蒙斯凯的附录。第3部分由第2部分和塞尔默序列（@thm:tdsc-selmer-sequence）推出，因为$s = r + \dim$即Ш$[2]$。由卡塞尔配对，Ш有限时其阶为$A \times A$，所以Ш$[2]$的维数为偶数［@silverman2009，第X章］。

第5章的表格对$n \leq 50$验证了第2部分。满足$n \equiv 5, 6, 7 \pmod 8$的17个无平方因子$n \leq 50$都有$s = 1$。其余14个有$s = 0$，但$n = 17$、34和41有$s = 2$。测试`TestTunnellDescent`用程序包`examples/T4/descent`检查$s$的奇偶性，并验证$s = 0$时图内尔判别法不成立。

所以，在假设Ш是有限的前提下，每一个平方自由数$n \equiv 5, 6, 7 \pmod 8$都是同余的。没有这个假设的话，截至2026年12月，对于大多数这类$n$，尚无经过引用证明其$n$同余的成果，而@sec:cnum-known列出了已证明的内容。对于$n \equiv 1, 2, 3 \pmod 8$，奇偶性预测其秩为偶数，可能是0、2或更多：$n = 41$是同余的，而$n = 1$不是。

::: check chk:cnum-twists
1. 把$E_{10}$写成$E_1$的扭转，并说明这两条曲线在哪个域上同构。
2. 从@eq:cnum-twist-count中找出$\#E_2(\mathbb{F}_{13})$和$\#E_3(\mathbb{F}_{13})$。
3. @thm:cnum-parity对$n = 13$、14 和 17 的预测是什么？
:::
