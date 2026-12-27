---
title: 分母中的根式
---

$\frac{1}{\sqrt{2}}$以小数表示是什么？在计算器出现之前，人们必须手动计算 1 除以 $1.41421356$，这是一项繁复的工作。但 $\frac{1}{\sqrt{2}} = \frac{\sqrt{2}}{2}$，因为 $\frac{1}{\sqrt{2}} \cdot \frac{\sqrt{2}}{\sqrt{2}} = \frac{\sqrt{2}}{2}$。$1.41421356$的一半是 $0.70710678$，这可以通过手算轻松找到。分母为整数的分数更容易进行计算、比较和相加。

::: definition def:surd-rationalize (有理化分母)
**有理化分母**是指将一个分数改写成分母为有理数（不含根号）的形式。
:::

## 分母中有一个根

当分母是$k\sqrt{b}$且为$b > 0$时，我们把分子和分母都乘以$\sqrt{b}$。数值不变，因为我们乘以了$\frac{\sqrt{b}}{\sqrt{b}} = 1$。分母变为$k\sqrt{b}\sqrt{b} = kb$。

::: example ex:surd-one-root
(a) $\dfrac{6}{\sqrt{3}} = \dfrac{6\sqrt{3}}{\sqrt{3}\sqrt{3}} = \dfrac{6\sqrt{3}}{3} = 2\sqrt{3}$.

(b) $\dfrac{5}{2\sqrt{5}} = \dfrac{5\sqrt{5}}{2 \cdot 5} = \dfrac{\sqrt{5}}{2}$.

(c) $\sqrt{\dfrac{2}{3}} = \dfrac{\sqrt{2}}{\sqrt{3}} = \dfrac{\sqrt{2}\sqrt{3}}{3} = \dfrac{\sqrt{6}}{3}$.

（d）$\dfrac{1}{\sqrt{8}} = \dfrac{1}{2\sqrt{2}} = \dfrac{\sqrt{2}}{4}$。这里我们先化简$\sqrt{8}$。接着一个因子$\sqrt{2}$就够了，数值也保持较小。
:::

::: example ex:surd-not-rationalized
分数$\frac{\sqrt{3}}{\sqrt{12}}$的分母含有根号，所以它的分母没有被有理化。但它根本不是根式：由商的法则，$\frac{\sqrt{3}}{\sqrt{12}} = \sqrt{\frac{3}{12}} = \sqrt{\frac{1}{4}} = \frac{1}{2}$。务必先化简。
:::

## 分母中的一个和

那么$\frac{1}{\sqrt{3} - 1}$呢？如果乘以$\sqrt{3}$，分母变为$3 - \sqrt{3}$，仍含根号。诀窍是乘以$\sqrt{3} + 1$。在@ex:surd-expand(d)中我们看到，这样的乘积会消去根号。这里，
$$ \left(\sqrt{3} - 1\right)\left(\sqrt{3} + 1\right) = 3 + \sqrt{3} - \sqrt{3} - 1 = 2. $$

::: definition def:surd-conjugate (共轭根式)
设$p$、$q$和$r$为有理数，其中$r > 0$，$q \ne 0$，且$\sqrt{r}$是根式。$p + q\sqrt{r}$的**共轭根式**是$p - q\sqrt{r}$。同样地，$\sqrt{a} + \sqrt{b}$的共轭是$\sqrt{a} - \sqrt{b}$。
:::

$2 + 3\sqrt{5}$的共轭是$2 - 3\sqrt{5}$，$\sqrt{3} - 1 = -1 + \sqrt{3}$的共轭是$-1 - \sqrt{3}$，$\sqrt{7} - \sqrt{2}$的共轭是$\sqrt{7} + \sqrt{2}$。符号只在根式部分前改变。对于$\sqrt{3} - 1$，我们也可以使用$\sqrt{3} + 1$：它是该共轭的$-1$倍，作用相同。

::: example ex:surd-not-conjugate
数字$-2 - 3\sqrt{5}$不是$2 + 3\sqrt{5}$的共轭：两个符号都改变了，因此它是相反数。乘积$\left(2 + 3\sqrt{5}\right)\left(-2 - 3\sqrt{5}\right) = -\left(2 + 3\sqrt{5}\right)^2 = -49 - 12\sqrt{5}$仍含有根号。
:::

::: proposition prop:surd-conjugate-product (根式乘以其共轭)
设$p$、$q$和$r$为有理数，且满足$r \ge 0$。则
$$ \left(p + q\sqrt{r}\right)\left(p - q\sqrt{r}\right) = p^2 - q^2 r, $$
这个数是有理数。如果$\sqrt{r}$是根式，且$p$和$q$不全为0，那么这个数不为0。
:::

::: proof
我们运用分配律展开：
$$ \left(p + q\sqrt{r}\right)\left(p - q\sqrt{r}\right) = p^2 - pq\sqrt{r} + pq\sqrt{r} - q^2\left(\sqrt{r}\right)^2 = p^2 - q^2 r. $$
中间项相互抵消。结果由有理数的乘积和一个差构成，所以它是有理数。现在假设$\sqrt{r}$是根式且$p^2 - q^2 r = 0$。若$q \ne 0$，则$r = \frac{p^2}{q^2}$，所以由@prop:surd-sqrt-square得$\sqrt{r} = \left|\frac{p}{q}\right|$。这是一个有理数，这对根式不成立。所以$q = 0$，进而由$p^2 = 0$得$p = 0$。
:::

@fig:surd-conjugate展示了证明背后的恒等式，对于$x > y$的数：$(x + y)(x - y) = x^2 - y^2$。第四章完整研究了这一恒等式，即平方差公式。

::: figure fig:surd-conjugate {fig=s15-surd-conjugate width=0.9}
（a）边长$x$的正方形，从角上切去边长$y$的正方形后，剩下面积为$x^2 - y^2$。（b）切下深色条带，翻转它，放到浅色部分的右端。所得图形是一个边长为$x + y$和$x - y$的长方形。所以$(x + y)(x - y) = x^2 - y^2$。当$x = \sqrt{3}$、$y = 1$时，它给出$\left(\sqrt{3} + 1\right)\left(\sqrt{3} - 1\right) = 2$。
:::

为了有理化分母$p + q\sqrt{r}$，我们把分子和分母同时乘以其共轭根式。该命题说明新分母是有理数且不为0。

::: example ex:surd-conjugate
(a) $\dfrac{1}{\sqrt{3} - 1} = \dfrac{\sqrt{3} + 1}{\left(\sqrt{3} - 1\right)\left(\sqrt{3} + 1\right)} = \dfrac{\sqrt{3} + 1}{3 - 1} = \dfrac{\sqrt{3} + 1}{2}$.

(b) $\dfrac{4}{3 + \sqrt{5}} = \dfrac{4\left(3 - \sqrt{5}\right)}{9 - 5} = 3 - \sqrt{5}$.

(c) $\dfrac{\sqrt{2}}{\sqrt{6} + \sqrt{2}} = \dfrac{\sqrt{2}\left(\sqrt{6} - \sqrt{2}\right)}{6 - 2} = \dfrac{\sqrt{12} - 2}{4} = \dfrac{2\sqrt{3} - 2}{4} = \dfrac{\sqrt{3} - 1}{2}$.

(d) $\dfrac{1 + \sqrt{2}}{1 - \sqrt{2}} = \dfrac{\left(1 + \sqrt{2}\right)^2}{1 - 2} = -\left(3 + 2\sqrt{2}\right) = -3 - 2\sqrt{2}$.
:::

我们用小数验证（a）。左边是$\frac{1}{0.7320508} \approx 1.3660$，右边是$\frac{2.7320508}{2} \approx 1.3660$。两者一致。

::: pitfall pit:surd-conjugate-sign (分母是否总是变为正数？)
不，这并不是错误。在@ex:surd-conjugate(d)中，新的分母是$1 - 2 = -1$。负分母是可以接受的；我们可以将其符号移到前面。需要避免的错误是仅改变分母的符号：分子也必须乘以相同的共轭。
:::

## 用共轭比较根式

共轭也有助于比较彼此接近的根式。

::: example ex:surd-compare-conjugate
哪一个更大，$\sqrt{11} - \sqrt{10}$还是$\sqrt{10} - \sqrt{9}$？每个差值$\sqrt{n + 1} - \sqrt{n}$都是正数，并且我们将其乘以$\frac{\sqrt{n + 1} + \sqrt{n}}{\sqrt{n + 1} + \sqrt{n}} = 1$：
$$ \sqrt{n + 1} - \sqrt{n} = \frac{(n + 1) - n}{\sqrt{n + 1} + \sqrt{n}} = \frac{1}{\sqrt{n + 1} + \sqrt{n}}. $$
对于$n = 10$，分母$\sqrt{11} + \sqrt{10}$大于$n = 9$时的分母$\sqrt{10} + \sqrt{9}$。分母越大，分数越小。所以$\sqrt{11} - \sqrt{10} < \sqrt{10} - \sqrt{9}$。
:::

例题说明了@fig:surd-graph。差值$\sqrt{n + 1} - \sqrt{n}$随$n$增大而变小，所以$y = \sqrt{x}$的图象上升得越来越缓慢。

::: check chk:surd-denominators
1. 有理化分母：$\dfrac{10}{\sqrt{5}}$，$\dfrac{3}{2\sqrt{6}}$，$\dfrac{1}{\sqrt{12}}$。
2. 写出$5 - 2\sqrt{3}$的共轭根式，并计算它们的乘积。
3. 有理化$\dfrac{2}{\sqrt{5} + 1}$的分母。
:::
