---
title: 共轭与除法
---

除以实数很简单：$\frac{6 + 4i}{2} = 3 + 2i$。要除以像$1 - 2i$这样的数，先把分母变成实数。处理平方根时也有类似的技巧：
$$ \frac{1}{2 + \sqrt{3}} = \frac{2 - \sqrt{3}}{(2 + \sqrt{3})(2 - \sqrt{3})} = \frac{2 - \sqrt{3}}{4 - 3} = 2 - \sqrt{3}. $$
乘积$(2 + \sqrt{3})(2 - \sqrt{3})$中不含平方根。对于复数，用$a + bi$和$a - bi$做同样的处理。

::: definition def:cx-conjugate (共轭)
复数$z = a + bi$的**共轭**是复数
$$ \overline{z} = a - bi. $$
:::

::: lean def:cx-conjugate
:::

$\overline{z}$读作“z杠”。共轭保持实部不变，把虚部变号。例如，$\overline{3 + 4i} = 3 - 4i$，$\overline{-2i} = 2i$，$\overline{5} = 5$。数$z$和$\overline{z}$是一对：它们互为共轭。

::: proposition prop:cx-conj-rules (共轭的规则)
设$z = a + bi$和$w$为复数。则

（a）$z + \overline{z} = 2\operatorname{Re} z$和$z - \overline{z} = 2i\operatorname{Im} z$；

（b）$z\overline{z} = a^2 + b^2$，这是一个非负实数；而$z\overline{z} = 0$只在$z = 0$时成立；

（c）$\overline{z + w} = \overline{z} + \overline{w}$和$\overline{zw} = \overline{z}\,\overline{w}$；

（d）$\overline{\overline{z}} = z$；$\overline{z} = z$当且仅当$z$是实数时成立。
:::

::: proof
（a）$(a + bi) + (a - bi) = 2a$和$(a + bi) - (a - bi) = 2bi$。

（b）由法则$(x + y)(x - y) = x^2 - y^2$，
$$ z\overline{z} = (a + bi)(a - bi) = a^2 - b^2 i^2 = a^2 + b^2. $$ {#eq:cx-norm}
两个实数的平方和非负，且仅当 $a = 0$ 和 $b = 0$ 时为 0。

（c）和的情形逐项成立。对于积，设$w = c + di$。由@eq:cx-product，$zw = (ac - bd) + (ad + bc)i$，所以$\overline{zw} = (ac - bd) - (ad + bc)i$。又由@eq:cx-product，
$$ \overline{z}\,\overline{w} = (a - bi)(c - di) = (ac - bd) + (-ad - bc)i. $$
两个结果相等。

（d）$\overline{z} = z$表示$-b = b$，即$b = 0$。
:::

::: lean prop:cx-conj-rules
:::

@fig:cx-conj-grid以表格的形式展示了规则（b）。两个含有$i$的格子相互抵消，含有$i^2$的格子给出$+b^2$。

::: figure fig:cx-conj-grid {fig=s23-cx-conj-grid width=0.85}
复数与它的共轭相乘。(a) 格子$-abi$和$abi$相互抵消，且$-b^2 i^2 = b^2$，所以乘积是实数$a^2 + b^2$。(b) $(3 + 4i)(3 - 4i) = 9 + 16 = 25$。
:::

## 除法

设$w \ne 0$。商$\frac{z}{w}$是满足$qw = z$的数$q$。求它时，把分子和分母都乘以$\overline{w}$：
$$ \frac{z}{w} = \frac{z\,\overline{w}}{w\,\overline{w}}. $$ {#eq:cx-divide}
由@prop:cx-conj-rules（b），分母$w\overline{w}$是正实数，把$z\overline{w}$的实部和虚部都除以它。$q$满足$qw = z$，因为$\frac{z\overline{w}}{w\overline{w}}\,w = z\,\frac{\overline{w}w}{w\overline{w}} = z$。取$z = 1$和$w = a + bi$，得到它的逆：
$$ \frac{1}{a + bi} = \frac{a - bi}{a^2 + b^2} = \frac{a}{a^2 + b^2} - \frac{b}{a^2 + b^2}\,i. $$ {#eq:cx-inverse}

::: example ex:cx-divide
$$ \frac{3 + 4i}{1 - 2i} = \frac{(3 + 4i)(1 + 2i)}{(1 - 2i)(1 + 2i)} = \frac{3 + 6i + 4i + 8i^2}{1 + 4} = \frac{-5 + 10i}{5} = -1 + 2i. $$
验证：$(-1 + 2i)(1 - 2i) = -1 + 2i + 2i - 4i^2 = 3 + 4i$。又有$\frac{1}{2 + i} = \frac{2 - i}{5} = \frac{2}{5} - \frac{1}{5}i$，以及$\frac{1}{i} = \frac{-i}{1} = -i$，与第3节相同。
:::

::: example ex:cx-linear
解 $(1 + i)z = 3 - i$。除以 $1 + i$：
$$ z = \frac{3 - i}{1 + i} = \frac{(3 - i)(1 - i)}{(1 + i)(1 - i)} = \frac{3 - 3i - i + i^2}{2} = \frac{2 - 4i}{2} = 1 - 2i. $$
验证：$(1 + i)(1 - 2i) = 1 - 2i + i - 2i^2 = 3 - i$。
:::

每一个非零的复数都有一个逆元，且四则运算在$\mathbb{C}$中如同在$\mathbb{R}$中一样成立，不会出现除以零的情况。在后续的卷册中，具有这些性质的数集被称为一个[域]{.idx}。

::: pitfall pit:cx-divide-parts (不要部分除以部分)
$\frac{6 + 8i}{2 + 4i}$不等于$3 + 2i$。用乘法验证：$(3 + 2i)(2 + 4i) = 6 + 12i + 4i + 8i^2 = -2 + 16i$，结果不是$6 + 8i$。只有分母是实数时，才能把分子的实部和虚部分别除以分母。正确的商是$\frac{(6 + 8i)(2 - 4i)}{20} = \frac{44 - 8i}{20} = \frac{11}{5} - \frac{2}{5}i$。
:::

::: check chk:cx-conjugate
1. 求$4 - 7i$、$-3i$和$6$的共轭。
2. 计算 $(5 + 2i)(5 - 2i)$。
3. 计算 $\frac{2 + 3i}{1 + i}$ 和 $\frac{1}{3 - 4i}$，并通过乘法验证第一个结果。
:::
