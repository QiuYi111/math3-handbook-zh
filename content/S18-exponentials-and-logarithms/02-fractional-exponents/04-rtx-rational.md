---
title: 有理指数
---

我们知道$a^{1/n}$。$8^{2/3}$应该是什么？指数$\frac{2}{3}$是$2 \cdot \frac{1}{3}$，所以法则$\left(a^m\right)^n = a^{mn}$提示$8^{2/3} = \left(8^{1/3}\right)^2 = 2^2 = 4$，也提示$8^{2/3} = \left(8^2\right)^{1/3} = \sqrt[3]{64} = 4$。两种方法都得到4，第2节的@prop:rtx-power-root说明它们总是相等的。

## 定义

::: definition def:rtx-rational-exponent (有理指数)
设$a > 0$。设$m$是整数，$n \ge 1$是正整数。底数$a$的**有理指数**$\frac{m}{n}$次幂为

$$a^{m/n} = \left(\sqrt[n]{a}\right)^m = \sqrt[n]{a^m}.$$
:::

当$n = 1$时，这就是S15中的幂$a^m$；当$m = 1$时，这是第3节中的$a^{1/n}$。由@prop:rtx-power-root，定义中的两种形式相等。幂$a^{m/n}$总是正数。

::: example ex:rtx-compute
计算 (a) $8^{2/3}$，(b) $27^{-4/3}$，(c) $\left(\frac{1}{16}\right)^{3/4}$ 和 (d) $32^{0.4}$。

(a) $8^{2/3} = \left(\sqrt[3]{8}\right)^2 = 2^2 = 4$.

(b) $27^{-4/3} = \left(\sqrt[3]{27}\right)^{-4} = 3^{-4} = \frac{1}{81}$.

(c) $\left(\frac{1}{16}\right)^{3/4} = \left(\frac{1}{2}\right)^3 = \frac{1}{8}$.

（d）$0.4 = \frac{2}{5}$，所以 $32^{0.4} = \left(\sqrt[5]{32}\right)^2 = 2^2 = 4$。
:::

## 一个分数，多种名称

分数$\frac{2}{3}$也可以写成$\frac{4}{6}$和$\frac{-6}{-9}$。用$m$和$n$定义时，对分数的每种写法必须给出同一个幂。否则$8^{2/3}$会有两个值。

::: proposition prop:rtx-well-defined (幂不会依赖于分数的名称。)
设 $a > 0$。若 $\frac{m}{n} = \frac{p}{q}$，其中整数为 $n, q \ge 1$，则 $a^{m/n} = a^{p/q}$。
:::

::: proof
设$x = a^{m/n}$和$y = a^{p/q}$。由定义可知，$x > 0$和$x^n = a^m$，同样地，$y > 0$和$y^q = a^p$。则$x^{nq} = \left(x^n\right)^q = a^{mq}$和$y^{nq} = \left(y^q\right)^n = a^{pn}$。由$\frac{m}{n} = \frac{p}{q}$得$mq = pn$。所以$x^{nq} = y^{nq}$，且$x$和$y$为正数。由@prop:rtx-power-order得$x = y$。
:::

## 有理指数的运算法则

::: theorem thm:rtx-laws (有理指数的指数法则)
设$a > 0$和$b > 0$，设$r$和$s$为有理数。则

1. $a^r \cdot a^s = a^{r+s}$;
2. $\dfrac{a^r}{a^s} = a^{r-s}$;
3. $\left(a^r\right)^s = a^{rs}$;
4. $(ab)^r = a^r b^r$;
5. $\left(\dfrac{a}{b}\right)^r = \dfrac{a^r}{b^r}$.
:::

::: proof
想法是将每一个幂写成一个根的整数次幂，然后使用整数指数的运算法则（@thm:exp-laws-integers）。

1和2。把$r = \frac{m}{n}$和$s = \frac{p}{n}$写成同分母$n$的分数，并令$u = \sqrt[n]{a}$。由定义，$a^r = u^m$，$a^s = u^p$。所以$a^r a^s = u^{m+p} = a^{(m+p)/n} = a^{r+s}$，$\frac{a^r}{a^s} = u^{m-p} = a^{r-s}$。

3. 写成$r = \frac{m}{n}$和$s = \frac{p}{q}$，并令$u = \sqrt[nq]{a}$，所以$u^{nq} = a$。由@prop:rtx-well-defined，$a^r = a^{mq/(nq)} = u^{mq}$。令$v = \left(a^r\right)^{1/q}$。它是正数，且$v^q = a^r = u^{mq} = \left(u^m\right)^q$，所以由@prop:rtx-power-order得$v = u^m$。因此$\left(a^r\right)^s = v^p = u^{mp} = a^{mp/(nq)} = a^{rs}$。

4. 记$r = \frac{m}{n}$。由@prop:rtx-product，有$\sqrt[n]{ab} = \sqrt[n]{a} \cdot \sqrt[n]{b}$。两边同时取$m$次幂，并使用$(uv)^m = u^m v^m$。

5. 相同的证明使用@prop:rtx-quotient。
:::

所以S15的所有法则依然成立。我们用它们来化简含根号的表达式。

::: example ex:rtx-laws
化简，其中$x > 0$：(a)$\sqrt{x} \cdot \sqrt[3]{x}$，(b)$\dfrac{x^{3/4}}{x^{1/4}}$，(c)$\left(x^{2/3}\right)^{9}$，(d)$\sqrt[3]{x\sqrt{x}}$。

(a) $x^{1/2} \cdot x^{1/3} = x^{1/2 + 1/3} = x^{5/6} = \sqrt[6]{x^5}$.

(b) $x^{3/4 - 1/4} = x^{1/2} = \sqrt{x}$.

(c) $x^{(2/3) \cdot 9} = x^6$.

（d）$x\sqrt{x} = x^{1} \cdot x^{1/2} = x^{3/2}$，所以 $\sqrt[3]{x\sqrt{x}} = \left(x^{3/2}\right)^{1/3} = x^{1/2} = \sqrt{x}$。
:::

## 纸张尺寸

一张A4纸约为210毫米×297毫米。A0、A1、A2等尺寸按两条规则确定。A0的面积为$1 \text{ m}^2$。把一张纸沿长边中点对半剪开，就得到下一号尺寸，两半与原纸形状相同。@fig:rtx-paper展示了这些剪法。

::: figure fig:rtx-paper {fig=s18-rtx-paper width=0.75}
一张A0纸裁成A1、A2、A3、A4和A5。每次裁剪使面积减半，但保持形状：长边是短边的$\sqrt{2}$倍。
:::

::: example ex:rtx-paper
求 A0 纸张和 A4 纸张的边长。

设一张纸的两边为$x$和$y$，且$y > x$。纸的一半两边为$\frac{y}{2}$和$x$，形状相同意味着$\frac{y}{x} = \frac{x}{y/2}$。所以$y^2 = 2x^2$，$y = 2^{1/2} x$。对A0，$xy = 2^{1/2}x^2 = 1$，所以$x^2 = 2^{-1/2}$，且

$$x = 2^{-1/4} \approx 0.841 \text{ m}, \qquad y = 2^{1/2} \cdot 2^{-1/4} = 2^{1/4} \approx 1.189 \text{ m}.$$

A4 经过 4 次裁剪得到，两次裁剪将每边减半。因此 A4 的边长为 $2^{-1/4} \cdot 2^{-2} = 2^{-9/4} \approx 0.210$ 米 和 $2^{1/4} \cdot 2^{-2} = 2^{-7/4} \approx 0.297$ 米，即纸张的 210 毫米由 297 毫米。
:::

## 为何底数必须为正数

::: pitfall pit:rtx-negative-base ($(-8)^{1/3}$是什么？)
容易想到写$(-8)^{1/3} = \sqrt[3]{-8} = -2$。但$\frac{1}{3} = \frac{2}{6}$，而用$\frac{2}{6}$按定义会得到$(-8)^{2/6} = \sqrt[6]{(-8)^2} = \sqrt[6]{64} = 2$。同一个幂不能既等于$-2$又等于2。底数为负数时，@prop:rtx-well-defined不成立，运算法则也不成立：$\left((-8)^2\right)^{1/2} = 8$，而不是$-8$。所以本书只在底数为正数时使用有理指数。求负数的立方根时，用根号写成$\sqrt[3]{-8}$。
:::

@fig:rtx-negative-base展示了从$-8$出发的两条路径，最终到达不同的数值。

::: figure fig:rtx-negative-base {fig=s18-rtx-negative-base width=0.9}
从$-8$出发的两条路径。上面走立方根，得$-2$。下面先平方得64，再开六次方根得2。指数$\frac{1}{3}$和$\frac{2}{6}$相等，但两条路径得到的数不同。
:::

许多计算器对$(-8)^{1/3}$会报错，有些则给出复数，这在S23中会遇到。两个答案都符合本节的规则。

## 曲线上的点

对于底数为2的情况，我们现在知道在每一个有理数$2^x$处的值$x$。@fig:rtx-points展示了以$x$为步长的$\frac{1}{4}$的点$(x, 2^x)$。这些点位于一条平滑上升的曲线上。它们之间存在空隙，出现在无理数如$x = \sqrt{2}$处。第三章填补了这些空隙。

::: figure fig:rtx-points {fig=s18-rtx-points width=0.8}
步长为$\frac{1}{4}$时$\left(x, 2^x\right)$的点，起点为$x = -2, -\frac{7}{4}, \ldots, 3$。大圆点对应整数指数。在两个点之间的$x = \sqrt{2}$处，$2^x$是多少？
:::

::: check chk:rtx-rational
1. 计算$9^{3/2}$、$16^{-3/4}$、$\left(\frac{27}{8}\right)^{2/3}$和$100^{0.5}$。
2. 对$x > 0$，把$\sqrt[4]{x^3}$、$\dfrac{1}{\sqrt[3]{x}}$和$x^2\sqrt{x}$写成$x$的幂。
3. 在$a, b > 0$的条件下，化简$\left(a^{1/2} b^{1/3}\right)^6$。
4. $2^{2/3}$、$4^{1/3}$和$8^{2/9}$中哪些相等？理由是什么？
:::
