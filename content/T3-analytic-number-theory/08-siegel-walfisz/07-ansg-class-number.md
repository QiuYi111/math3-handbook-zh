---
title: 类数
---

## 数二次型

西格尔定理是为了回答一个古老的问题。高斯研究了判别式$D = b^2 - 4ac$固定、系数$a, b, c$为整数的二次型$a X^2 + b XY + c Y^2$。对$D < 0$和$a > 0$，他在每一类形式中找到一个系数较小的形式。这样的形式称为*约化形式*。约化形式是满足下列条件的三元组$(a, b, c)$：
$$ b^2 - 4ac = D , \qquad -a < b \le a \le c , \qquad \text{and } b \ge 0 \text{ if } a = c . $$ {#eq:ansg-reduced}
设$D < 0$为基本判别式。*类数*$h(D)$是判别式为$D$的约化形式的个数。（于是所有形式都是本原的：如果$d > 1$同时整除$a$、$b$和$c$，那么$\frac{D}{d^2}$也是一个判别式，但这对基本判别式$D$是不可能的。）

::: example ex:ansg-class-numbers (手算两个类数)
由$4ac = b^2 + |D| \le a^2 + |D|$和$c \ge a$得$a \le \sqrt{|D|/3}$。

*$D = -23$。* 这里$a \le 2$，且$b$是奇数。所以$b = \pm 1$，并且$ac = \frac{1 + 23}{4} = 6$。约化形式是$(1, 1, 6)$、$(2, 1, 3)$和$(2, -1, 3)$，因此$h(-23) = 3$。

*$D = -163$。* 这里$a \le 7$，所以$b = \pm 1, \pm 3, \pm 5, \pm 7$，而$ac = \frac{b^2 + 163}{4}$可以是$41$、$43$、$47$或$53$。这些都是素数，所以$a = 1$。只剩下$(1, 1, 41)$，因此$h(-163) = 1$。
:::

狄利克雷的解析类数公式把这个计数与一个L值联系起来：对每个基本判别式$D < -4$，
$$ L(1, \chi_D) = \frac{\pi \, h(D)}{\sqrt{|D|}} . $$ {#eq:ansg-class-formula}
对于$D = -3$和$D = -4$，我们有$h(D) = 1$，而右边必须分别除以$3$和$2$。我们引用这个公式。取$D = -163$时它给出$\frac{\pi}{\sqrt{163}} = 0.246069\dots$，取$D = -23$时它给出$\frac{3 \pi}{\sqrt{23}} = 1.965202\dots$。Go 包将两边按十位数字进行比较。

## 类数趋于无穷大

::: corollary cor:ansg-class-number (类数的增长)
对于每一个$\varepsilon > 0$，都存在一个$C(\varepsilon) > 0$，使得对于每一个基本判别式$D < 0$
$$ h(D) \ge C(\varepsilon) \, |D|^{\frac12 - \varepsilon} . $$ {#eq:ansg-class-number}
所以 $h(D) \to \infty$ 对于 $D \to -\infty$，每一个数 $h$ 只对应有限多个 $D$。对于 $\varepsilon < \frac12$，该常数不具备有效性。
:::

::: proof
由@eq:ansg-class-formula，对一切$D < 0$有$h(D) \ge \frac{\sqrt{|D|}}{\pi} L(1, \chi_D)$，且等号仅在$D < -4$时成立。特征$\chi_D$模$|D|$是实的、本原的。因此@thm:ansg-siegel给出该结论。
:::

另一方面，@exr:ansg-upper-l-one对$D < -4$给出$h(D) \le \frac{\sqrt{|D|}}{\pi} (\log |D| + 2)$。所以$\log h(D) \sim \frac12 \log |D|$。@fig:ansg-class-number展示了这种增长。

::: figure fig:ansg-class-number {fig=t3-ansg-class-number width=0.95}
类数$h(D)$对应基本判别式$-2000 \le D < 0$（点）和曲线$\frac{\sqrt{|D|}}{\pi}$（虚线）。若满足$L(1, \chi_D) = 1$，则该点位于曲线上。圆圈标出九个具有$h(D) = 1$的判别式。
:::

## 一个无法穷尽的有限列表

直到$|D| = 10^6$为止，类数等于$1$的恰好是这九个数：$D = -3, -4, -7, -8, -11, -19, -43, -67, -163$。由@cor:ansg-class-number可知，完整的列表是有限的。但该推论并未说明应在何处停止。搜索到任何界限之后，界限之外仍可能还有一个$D$。

Tatuzawa 定理接近这一点。如果$h(D) = 1$且$D < -4$，则$L(1, \chi_D) = \frac{\pi}{\sqrt{|D|}}$。由@thm:ansg-tatuzawa取$\varepsilon = \frac14$可知，这至少为$\frac{1}{64 \cdot 7776} |D|^{-1/4}$，至多有一个例外。所以$|D| \le (64 \cdot 7776 \, \pi)^4 < 6 \cdot 10^{24}$，在此界限之外，至多有一个$D$满足类数$1$。K. Heegner、A. Baker 和 H. Stark 用其他方法证明了它不存在[@heegner1952；@baker1966；@stark1967]。

对所有类数，现在已有一个有效定理。D. Goldfeld 在1976年证明：若椭圆曲线的 L 函数在其中心点处的零点阶数足够高，则可对所有$h(D)$给出有效的下界[@goldfeld1976]。B. Gross 和 D. Zagier 找到了一条满足条件的曲线，其零点阶数为$3$[@gross1986]。

::: theorem thm:ansg-goldfeld-gross-zagier (Goldfeld、Gross 与 Zagier)
存在一个可计算的常数$C > 0$，使得对每一个基本判别式$D < 0$
$$ h(D) \ge \frac1C \, \log |D| \, \prod_{\substack{p \mid D \\ p \neq P}} \Big( 1 - \frac{\lfloor 2 \sqrt p \rfloor}{p + 1} \Big) , $$ {#eq:ansg-goldfeld-gross-zagier}
其中$P$是整除$D$的最大质数。可以取$C = 7000$。
:::

我们不证明这一点。该命题及常数见于[@oesterle1985, 定理 1 和第 5.1 节]。这个界比 Siegel 的界小得多，用对数代替了几乎$\sqrt{|D|}$。但它仍留下一个有限搜索。M. Watkins 利用这样的界和进一步的想法，找到了所有满足$h(D) \le 100$的$D$[@watkins2004]。

::: check chk:ansg-class-number
1. 求所有满足$D = -15$的约化形式。
2. 假设$h(D) \ge \frac{1}{10} |D|^{1/4}$对所有基本$D < 0$都已证明。为了找到所有满足$h(D) = 1$的$D$，必须搜索多远？
3. 为什么@eq:ansg-goldfeld-gross-zagier中的乘积是正数？
:::
