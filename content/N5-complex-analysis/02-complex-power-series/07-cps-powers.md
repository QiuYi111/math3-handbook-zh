---
title: 幂与方根
---

对于$x > 0$和实数$a$，N1定义了实功率$x^a = e^{a \ln x}$（@def:real-power）。借助对数的一个分支，同一公式也适用于复数，而分支的选择就相当于功率的选择。

::: definition def:cps-power (复数幂)
设$L$是开集$U$上的一个对数分支，且设$a \in \mathbb{C}$。则$U$上的函数$z \mapsto e^{a L(z)}$是**复幂**（complex power）$z^a$的一个分支。对于$z \ne 0$，**主值幂**（principal power）是
$$ z^a = e^{a \operatorname{Log} z} . $$ {#eq:cps-principal-power}
**主平方根**是 $\sqrt{z} = z^{1/2} = e^{\frac12 \operatorname{Log} z} = \sqrt{|z|} \, e^{i \operatorname{Arg}(z)/2}$，具有 $\sqrt{0} = 0$。
:::

::: lean def:cps-power
:::

幂的一个分支$e^{aL(z)}$在$U$上是全纯的：它是全纯函数（对数与指数函数）的复合。由链式法则，
$$ \frac{d}{dz} e^{a L(z)} = \frac{a}{z} \, e^{a L(z)} = a \, e^{(a - 1) L(z)} . $$
所以$z^a$的导数是$a z^{a-1}$，这里出现的幂用的是同一个分支。主值幂在割平面$\mathbb{C}^-$上是全纯的。

## 所有值

由@eq:cps-all-logs知，$z \ne 0$的对数是$\operatorname{Log} z + 2\pi i k$。所以$z^a$的各分支在$z$处能取到的值是
$$ e^{a(\operatorname{Log} z + 2\pi i k)} = z^a \, e^{2\pi i k a} , \qquad k \in \mathbb{Z} , $$ {#eq:cps-all-powers}
其中包含主值幂$z^a$。当$(k - k') a$是整数时，其中两个值相等（@thm:cps-exp-periodic）。若$a$是整数，所有值都与通常意义下的幂$z^a$一致。若$a = p/q$（最简分数），则恰有$q$个不同的值，即主值乘以$q$次单位根。否则有无穷多个值。

::: example ex:cps-i-to-i (数$i^i$)
$i$的主对数是$i\pi/2$，所以主值是$i^i = e^{i \cdot i\pi/2} = e^{-\pi/2} = 0.2079$，它是一个实数。由@eq:cps-all-powers，所有值都是$e^{-\pi/2 - 2\pi k}$，其中$k$取整数；而且它们全是实数。$k = -1$时，值为$e^{3\pi/2} = 111.3$。
:::

## 主平方根

主平方根把主辐角减半。因为在割平面上$\operatorname{Arg} z \in (-\pi, \pi)$，所以根$\sqrt{z}$的辐角在$(-\pi/2, \pi/2)$内，因而它位于右半平面$\operatorname{Re} w > 0$。

::: proposition prop:cps-sqrt (平方根把割平面映到一个半平面上)
主平方根把割平面$\mathbb{C}^-$一一地映到半平面$H = \{ w : \operatorname{Re} w > 0 \}$上，它的反函数是$w \mapsto w^2$。它的导数是$1/(2\sqrt{z})$。
:::

::: proof
我们看到 $\sqrt{z} \in H$，以及 $(\sqrt z)^2 = z$。设 $w \in H$，并将 $w = |w| e^{i\varphi}$ 用 $\varphi \in (-\pi/2, \pi/2)$ 表示。然后 $w^2 = |w|^2 e^{2i\varphi}$ 用 $2\varphi \in (-\pi, \pi)$，所以得到 $w^2 \in \mathbb{C}^-$，$\operatorname{Arg}(w^2) = 2\varphi$，和 $\sqrt{w^2} = |w| e^{i\varphi} = w$。因此这两个映射是互为逆映射。导数是 $\frac12 z^{-1/2} = 1/(2\sqrt z)$，根据上述规则。
:::

::: lean prop:cps-sqrt
:::

@fig:cps-sqrt画出了割平面的极坐标网格及其像。

::: figure fig:cps-sqrt {fig=n5-cps-sqrt width=0.75}
(a) 割平面$\mathbb{C} \setminus (-\infty, 0]$，有圆$|z| = 1, 2, 3, 4$，以及角度为$k\pi/4$的射线（$k = -3, \dots, 3$）。(b) 它们在$\sqrt{z}$下的像：半径为$1$、$1.414$、$1.732$和$2$的半圆，以及右半平面中角度为$k\pi/8$的射线。切口的两侧分别映到虚轴的两个半轴。
:::

主平方根在负半轴上不连续，@exr:cps-no-sqrt表明：任何平方根都不能在以$0$为圆心的整个圆周上连续。

::: pitfall pit:cps-power-rules
规则$(zw)^a = z^a w^a$和$(z^a)^b = z^{ab}$对主值幂不成立：$\sqrt{-1} \cdot \sqrt{-1} = -1$，而$\sqrt{(-1)(-1)} = 1$。规则$z^a z^b = z^{a+b}$对某一分支成立，因为$e^{aL} e^{bL} = e^{(a+b)L}$。
:::

## 二项式级数

N1 证明了牛顿二项式级数$(1 + x)^a = \sum_n \binom{a}{n} x^n$：当$a$是实数且$|x| < 1$时成立（@thm:binomial-series）。二项式系数
$$ \binom{a}{n} = \frac{a(a - 1) \cdots (a - n + 1)}{n!} $$
对复数$a$也有意义，这个级数（二项式级数）也成立。

::: proposition prop:cps-binomial (二项式级数)
设$a \in \mathbb{C}$，$|z| < 1$，取主值幂，则
$$ (1 + z)^a = \sum_{n=0}^{\infty} \binom{a}{n} z^n . $$ {#eq:cps-binomial}
:::

::: proof
若$a$是非负整数，则和是有限的，@eq:cps-binomial就是二项式公式。否则，对所有$n$都有$\binom{a}{n} \ne 0$，并且
$$ \left| \binom{a}{n} \Big/ \binom{a}{n+1} \right| = \frac{n + 1}{|a - n|} \to 1 , $$
所以该级数的收敛半径是$1$。把它的和记作$B(z)$。由$(n + 1) \binom{a}{n+1} = (a - n) \binom{a}{n}$，$(1 + z) B'(z)$中$z^n$的系数是
$$ (n + 1) \binom{a}{n+1} + n \binom{a}{n} = a \binom{a}{n} , $$
以及$(1 + z) B' = a B$在圆盘上。主幂$P(z) = (1 + z)^a$在圆盘上全纯且非零，且$(1 + z) P' = a P$。于是
$$ \left( \frac{B}{P} \right)' = \frac{B' P - B P'}{P^2} = \frac{1}{P} \left( B' - \frac{a B}{1 + z} \right) = 0 , $$
所以$B/P$在圆盘（@thm:hol-zero-derivative）上为常数。在$z = 0$处，$B$和$P$均为$1$，因此$B = P$。
:::

::: lean prop:cps-binomial
:::

当$a = 1/2$时，该命题给出主平方根的级数：
$$ \sqrt{1 + z} = 1 + \frac{z}{2} - \frac{z^2}{8} + \frac{z^3}{16} - \frac{5 z^4}{128} + \cdots , \qquad |z| < 1 . $$

::: check chk:cps-powers
1. 计算$2^i$的主值，以及$1^{1/4}$的所有值。
2. 证明$|z^a| = |z|^{\operatorname{Re} a} e^{-\operatorname{Im} a \operatorname{Arg} z}$对于主幂成立。
3. 求$(1 + z)^i$的级数前三项。
:::
