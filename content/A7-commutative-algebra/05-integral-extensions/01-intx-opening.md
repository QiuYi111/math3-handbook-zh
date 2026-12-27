---
title: $x^2 - x + 1$的一个根
---

A4 研究了@def:idom-quadratic-ring的二次整数环$\mathbb{Z}[\sqrt d]$，以及@def:idom-norm的范数$N(a + b\sqrt d) = a^2 - db^2$。当$d = -3$时，环$\mathbb{Z}[\sqrt{-3}]$有两种分解
$$ 4 = 2 \cdot 2 = (1 + \sqrt{-3})(1 - \sqrt{-3}) $$ {#eq:intx-four}
分解为不可约元素，正如A4所@sec:ufd-failure的。A4所@rem:idom-other-rings指向了一个更好的环。设
$$ \omega = \frac{1 + \sqrt{-3}}{2} , \qquad \omega^2 = \frac{1 + 2\sqrt{-3} - 3}{4} = \omega - 1 . $$ {#eq:intx-omega}
所以$\omega$是$x^2 - x + 1$的一个根。A4改用$x^2 + x + 1$的根$(-1 + \sqrt{-3})/2 = \omega - 1$，两者得到相同的环。

## 为什么$\omega$表现得像一个整数

关系式$\omega^2 = \omega - 1$让我们能将$\omega$的任意次幂写成$a + b\omega$的形式，其中$a$和$b$为整数。因此，以$\omega$为变量、系数为整数的多项式环$\mathbb{Z}[\omega]$就是这些数的集合，构成平面中的一个格（@fig:intx-opening）。作为阿贝尔群，它由$1$和$\omega$生成。共轭$\bar\omega = 1 - \omega$满足$\omega + \bar\omega = 1$和$\omega\bar\omega = 1$，所以
$$ N(a + b\omega) = (a + b\omega)(a + b\bar\omega) = a^2 + ab + b^2 $$
是一个整数。在$\mathbb{Z}[\omega]$中，@eq:intx-four的两个分解变成同一个。确实有$1 + \sqrt{-3} = 2\omega$和$1 - \sqrt{-3} = 2\bar\omega$，而$\omega$是单位，其逆元为$\bar\omega$。因此，$(1 + \sqrt{-3})(1 - \sqrt{-3}) = 2 \cdot 2 \cdot \omega\bar\omega$的分解是$2 \cdot 2$，仅相差单位。A4中的@exr:ufd-eisenstein-integers表明$\mathbb{Z}[\omega]$是欧几里得整环，所以它具有唯一分解。

数$\tfrac12$不同。它的幂$2^{-k}$分母逐渐增大，且它们生成的$\mathbb{Q}$的子群不是有限生成的。区别在于首项系数。数$\omega$是某个首项系数为$1$的多项式的根，而$\tfrac12$是$2x - 1$的根，且@sec:intx-closure表明它不是任何整系数首一多项式的根。

## 数域的整数

数域是$K$对$\mathbb{Q}$的有限扩域。狄德金把$K$中作为整系数首一多项式之根的数定义为它的整数[@dedekind1871]。在$\mathbb{Q}(\sqrt{-3})$中，这些是形如$a + b\omega$的数，而不仅仅是形如$a + b\sqrt{-3}$的数。在$\mathbb{Q}(\sqrt{-5})$中，它们是形如$a + b\sqrt{-5}$的数，而A4证明了那里唯一分解不成立。狄德金的理想在每个数域中都恢复了唯一分解，这是第10章的主题。

本章讨论任意一对环$A \subseteq B$，代替$\mathbb{Z} \subseteq K$。这些环都是可交换环且含$1$，正如本书各处所述。@sec:intx-integral定义整元素，并证明它们构成一个环。@sec:intx-closure求出$\mathbb{Z}$在每个二次域中的整闭包。@sec:intx-going-up和@sec:intx-going-down将$B$的素理想与$A$的素理想进行比较，@sec:intx-gaussian对$\mathbb{Z} \subset \mathbb{Z}[i]$给出结果。@sec:intx-finite利用迹形式证明：整闭的诺特整环在有限可分扩张中的整闭包是有限模。

::: check chk:intx-opening
1. 证明 $\omega^3 = -1$，并将$\omega^5$写成$a + b\omega$。
2. 求一个以$(1 + \sqrt 5)/2$为根的整系数首一多项式。
3. 将$7$写成$\mathbb{Z}[\omega]$中两个元素的乘积，这两个元素的范数都为$7$。
:::
