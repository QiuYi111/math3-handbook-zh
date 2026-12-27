---
title: 四个用来计算的域
---

这是一个来自中学代数的问题：将$1/(1 + \sqrt 2 + \sqrt 3)$中的分母去根号。一个共轭无法消除所有根号，但连续使用两个共轭可以做到。首先将分子和分母同时乘以$1 + \sqrt 2 - \sqrt 3$。分母变为$(1 + \sqrt 2)^2 - 3 = 2\sqrt 2$，所以
$$ \frac{1}{1 + \sqrt 2 + \sqrt 3} = \frac{1 + \sqrt 2 - \sqrt 3}{2\sqrt 2} = \frac{\sqrt 2 + 2 - \sqrt 6}{4} . $$ {#eq:fext-rationalize}
答案是$1$、$\sqrt 2$、$\sqrt 3$和$\sqrt 6$的有理系数线性组合。本节说明为什么这样的答案总是存在。它考察四个域，每个域都是由有理数域或由$\mathbb{F}_2$添上一两个新元得到的，并在每个域中手算。

## 域 Q(√2)

A2 表明，形如$a + b\sqrt 2$（其中$a, b \in \mathbb{Q}$）的实数构成一个域$\mathbb{Q}(\sqrt 2)$（A2，@ex:fld-q-sqrt2）。和与积仍在集合中，因为
$$ (a + b\sqrt 2)(c + d\sqrt 2) = (ac + 2bd) + (ad + bc)\sqrt 2 , $$
以及共轭 $a - b\sqrt 2$ 给出逆：
$$ \frac{1}{a + b\sqrt 2} = \frac{a - b\sqrt 2}{a^2 - 2b^2} . $$
分母$a^2 - 2b^2$只在$a = b = 0$时为零，因为$\sqrt 2$是无理数。例如$1/(3 + 2\sqrt 2) = 3 - 2\sqrt 2$，因为$9 - 8 = 1$。每个元素只有一种这样的表示：若$a + b\sqrt 2 = 0$且$b \neq 0$，则$\sqrt 2 = -a/b$将是有理数。因此$1$和$\sqrt 2$构成$\mathbb{Q}(\sqrt 2)$在$\mathbb{Q}$上的一个基，而@fig:fext-opening的网格是这个基的图示。数$a^2 - 2b^2$是$a + b\sqrt 2$的范数，A4 曾用它来研究$\mathbb{Z}[\sqrt 2]$（A4，@sec:idom-quadratic）。@sec:fext-compute给出了本章每一个域的范数。

## 域 Q(√2, √3)

现在加上$\sqrt 3$。数的集合$\mathbb{Q}(\sqrt 2, \sqrt 3)$
$$ a + b\sqrt 2 + c\sqrt 3 + d\sqrt 6, \qquad a, b, c, d \in \mathbb{Q}, $$
对和封闭，并且根据表格$\sqrt 2 \cdot \sqrt 3 = \sqrt 6$、$\sqrt 2 \cdot \sqrt 6 = 2\sqrt 3$、$\sqrt 3 \cdot \sqrt 6 = 3\sqrt 2$，以及平方$2$、$3$和$6$，对乘法也封闭。答案@eq:fext-rationalize说明$1 + \sqrt 2 + \sqrt 3$的逆元在集合中。@ex:fext-inverse-sqrt23表明每个非零元素在集合中都有逆元。

::: example ex:fext-inverse-sqrt23 (两步求逆)
把元素写成$u + v\sqrt 3$，其中$u = a + b\sqrt 2$、$v = c + d\sqrt 2$在$\mathbb{Q}(\sqrt 2)$中。于是
$$ (u + v\sqrt 3)(u - v\sqrt 3) = u^2 - 3v^2 , $$
这个数位于$\mathbb{Q}(\sqrt 2)$中，而$u^2 - 3v^2$的逆由上面的$\mathbb{Q}(\sqrt 2)$公式得到。只要$u^2 - 3v^2 \neq 0$，这就成立。若$u^2 = 3v^2$且$v \neq 0$，则$\sqrt 3 = \pm u/v$将属于$\mathbb{Q}(\sqrt 2)$，而A2已表明这是不可能的（A2，@ex:fld-tower-sqrt2-sqrt3）。事实上，由$(a + b\sqrt 2)^2 = 3$推出$2ab = 0$和$a^2 + 2b^2 = 3$，因此$3$或$6$将是有理数的平方。对于$1 + \sqrt 2 + \sqrt 3$，我们有$u = 1 + \sqrt 2$和$v = 1$，所以$u^2 - 3v^2 = 2\sqrt 2$正是@eq:fext-rationalize的分母。
:::

所以$\sqrt 3$在$\mathbb{Q}(\sqrt 2)$上不是旧有的域，四个数$1$、$\sqrt 2$、$\sqrt 3$、$\sqrt 6$是$\mathbb{Q}(\sqrt 2, \sqrt 3)$在$\mathbb{Q}$上的一个基：若组合$u + v\sqrt 3$为零，则$v = 0$（否则$\sqrt 3 = -u/v$），进而$u = 0$。这个域是$\mathbb{Q}$上的四维空间，也是$\mathbb{Q}(\sqrt 2)$上的二维空间。

## 域 Q(∛2)

设$\theta = \sqrt[3]{2}$为2的实立方根，设$\mathbb{Q}(\theta)$为数$a + b\theta + c\theta^2$构成的集合，其中$a$、$b$、$c$是有理数。这些数的乘法由$\theta^3 = 2$给出：
$$ \theta \cdot \theta^2 = 2, \qquad \theta^2 \cdot \theta^2 = 2\theta . $$
求逆不能只靠一个共轭。要求$1 + \theta + \theta^2$的逆，回忆恒等式$(\theta - 1)(\theta^2 + \theta + 1) = \theta^3 - 1 = 1$。于是
$$ \frac{1}{1 + \sqrt[3]{2} + \sqrt[3]{4}} = \sqrt[3]{2} - 1 . $$ {#eq:fext-cbrt-inverse}
一般情形下没有现成的因子可猜，@sec:fext-compute用扩展欧几里得算法求逆。数$1$、$\theta$、$\theta^2$构成$\mathbb{Q}$上的一个基。若$a + b\theta + c\theta^2 = 0$且$(a, b, c) \neq 0$，则$\theta$将是$\mathbb{Q}$上某个次数至多为2的多项式的根，而@ex:fext-cbrt2-degree表明它并不是。域$\mathbb{Q}(\theta)$在$\mathbb{Q}$上的次数为3，且包含于$\mathbb{R}$中。2的另外两个立方根是$\omega\theta$和$\omega^2\theta$，其中$\omega$见图@fig:fext-cube-roots，它们不是实数。因此它们不在$\mathbb{Q}(\theta)$中。

::: figure fig:fext-cube-roots {fig=a5-fext-cube-roots width=0.6}
2的三个立方根在复平面上构成等边三角形，位于半径为$\sqrt[3]{2}$的圆上。只有$\theta = \sqrt[3]{2}$是实数。域$\mathbb{Q}(\theta)$包含于$\mathbb{R}$中，因此它既不含$\omega\theta$也不含$\omega^2\theta$，尽管三者有同一个多项式$x^3 - 2$。
:::

## 域 Q(i) 和 Q(ω)

高斯有理数$\mathbb{Q}(i) = \{a + bi : a, b \in \mathbb{Q}\}$是实部和虚部均为有理数的复数。它们构成一个域，其运算满足$1/(a + bi) = (a - bi)/(a^2 + b^2)$。

设$\omega = (-1 + \sqrt{-3})/2 = e^{2\pi i/3}$是$x^2 + x + 1$的一个根，于是$\omega^2 = -1 - \omega$，且$\omega^3 = 1$。由数$a + b\omega$构成的集合$\mathbb{Q}(\omega)$对乘法封闭：
$$ (a + b\omega)(c + d\omega) = ac + (ad + bc)\omega + bd\omega^2 = (ac - bd) + (ad + bc - bd)\omega . $$
$a + b\omega$的共轭是$a + b\omega^2 = (a - b) - b\omega$，且$(a + b\omega)(a + b\omega^2) = a^2 - ab + b^2$，除非$a = b = 0$，否则为正。因此$\mathbb{Q}(\omega)$是一个域。由于$\sqrt{-3} = 2\omega + 1$，它就是域$\mathbb{Q}(\sqrt{-3})$。单位根$i$和$\omega$将在第七章中再次出现，该章构建所有单位根所构成的域。

## 四元域

第四个域是有限的。设$\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$，并令$\alpha$为$x$（A4，@ex:rquo-f4）的等价类组成的集合。它的元素是$0$、$1$、$\alpha$和$\alpha + 1$，规则$\alpha^2 = \alpha + 1$给出了全部乘积。@fig:fext-f4展示了两个表格。这里$1 + 1 = 0$，所以$\mathbb{F}_4$的特征为2。基$1$、$\alpha$使它成为$\mathbb{F}_2$上的2维空间，因此它有$2^2 = 4$个元素。$\alpha$的幂遍历所有三个非零元素：$\alpha$、$\alpha^2 = \alpha + 1$、$\alpha^3 = 1$。

::: figure fig:fext-f4 {fig=a5-fext-f4 width=0.95}
域$\mathbb{F}_4$。左图和中图：它的加法表和乘法表，每个格子按其中的数值着色。右图：三个非零元素排在一个圆上，每条箭头表示乘以$\alpha$。经过三步箭头闭合，因为$\alpha^3 = 1$。所以非零元素构成一个3阶循环群。
:::

## 这四个域的共同点

这四个域中的每一个都是由更小的域$K$（这里是$\mathbb{Q}$或$\mathbb{F}_2$）添加一两个新元素得到的。每个域都是$K$上的有限维向量空间，其基由新元素的幂的乘积构成。在每个域中，都有一个$K$上的多项式给出乘法：$x^2 - 2$和$x^2 - 3$，$x^3 - 2$，$x^2 + 1$，$x^2 + x + 1$。并且在每个域中，求逆元都需要计算：取共轭、求$\theta^3 - 1$的一个因式，或查表。本章其余部分将把这三条事实对任意域精确表述。

::: check chk:fext-examples
1. 将$1/(1 - \sqrt 2)$写成$a + b\sqrt 2$的形式。
2. 在$\mathbb{Q}(\sqrt 2, \sqrt 3)$中，在基$1$、$\sqrt 2$、$\sqrt 3$、$\sqrt 6$下计算$(\sqrt 2 + \sqrt 3)^2$和$(\sqrt 2 + \sqrt 6)\sqrt 3$。
3. 在$\mathbb{Q}(\sqrt[3]{2})$中，在基$1$、$\sqrt[3]{2}$、$\sqrt[3]{4}$下计算$(1 + \sqrt[3]{2})^3$。
4. 在$\mathbb{F}_4$中，计算$(\alpha + 1)^2$以及$\alpha$的逆元。
:::
