---
title: 反函数的规则
---

反函数遵循一些规则，就像数的倒数遵循规则一样。本节我们用@prop:finv-check证明这些规则，还会遇到等于自身反函数的函数。

## 逆函数的逆

::: theorem thm:finv-double (反函数的反函数)
设$f$的定义域为$A$，值域为$B$。则$f^{-1}$是定义在值域$A$上的单射，且$(f^{-1})^{-1} = f$。
:::

::: proof
对函数$f^{-1}$（定义域$B$，值域$A$）和候选函数$g = f$（定义域为$A$）应用@prop:finv-check。由@prop:finv-cancel，对$B$中的每个$y$，$f(f^{-1}(y)) = y$；对$A$中的每个$x$，$f^{-1}(f(x)) = x$。这正是@prop:finv-check的两个条件。所以$f^{-1}$是单射，其反函数是$f$。
:::

用机器的话说：把反向机器倒过来运行，就得到原来的机器。用图像的话说：沿同一条线做两次镜像，就还原成原来的图像。

## 复合函数的反函数

先穿袜子，再穿鞋。要撤销这个过程，先脱鞋，再脱袜。最后一步最先被撤销。连续的机器也是如此。

::: theorem thm:finv-composite (复合函数的反函数)
设$f$是定义域为$A$、值域为$B$的单射，$g$是定义域为$B$、值域为$C$的单射。则$g \circ f$是定义域为$A$、值域为$C$的单射，且
$$ (g \circ f)^{-1} = f^{-1} \circ g^{-1}. $$
:::

::: proof
$g \circ f$的定义域是$A$，因为每个$f(x)$都属于$g$的定义域$B$。对于$C$中的每个$z$，都存在$B$中的某个$y$，使其$g(y)$；而这个$y$又对应$A$中的某个$x$，使其$f(x)$。因此$g \circ f$的值域是$C$。函数$h = f^{-1} \circ g^{-1}$的定义域是$C$。由@thm:fcomp-assoc和@prop:finv-cancel可知，对于$A$中的每个$x$，
$$ h\big((g \circ f)(x)\big) = f^{-1}\Big(g^{-1}\big(g(f(x))\big)\Big) = f^{-1}\big(f(x)\big) = x, $$
并且对$C$中的每个$z$，
$$ (g \circ f)\big(h(z)\big) = g\Big(f\big(f^{-1}(g^{-1}(z))\big)\Big) = g\big(g^{-1}(z)\big) = z. $$
由@prop:finv-check知，$g \circ f$是单射，其反函数是$h$。
:::

@fig:finv-socks展示了两排机器。正向一排先跑$f$再跑$g$。反向一排先跑$g^{-1}$再跑$f^{-1}$。

::: figure fig:finv-socks {fig=s17-finv-socks width=1}
上面一排先$f$再$g$，把$x$变成$z = g(f(x))$。下面反向一排先$g^{-1}$再$f^{-1}$，把$z$变回去，得到$x$。正向一排中最后运行的机器，在反向一排中最先运行。
:::

::: example ex:finv-linear-rows (线性函数作为一排机器)
函数$f(x) = 3x - 5$是“乘以3，再减去5”的一行。由@thm:finv-composite可知，它的逆是“加上5，再除以3”这一行。所以$f^{-1}(x) = \frac{x + 5}{3}$。一般地，$ax + b$与$a \ne 0$的组合是“先$m_a$，再$s_b$”这一行，按照第五章的记法，它的逆是“先$s_{-b}$，再$m_{1/a}$”这一行：
$$ (s_b \circ m_a)^{-1} = m_{1/a} \circ s_{-b}, \qquad \text{that is,} \qquad (ax + b) \text{ has the inverse } \frac{x - b}{a}. $$
:::

::: example ex:finv-moved (移动函数的反函数)
设$f$是一一对应的，且设$g(x) = f(x - h) + k$。求$g^{-1}$。

由@prop:fcomp-moves，得$g = s_k \circ f \circ s_{-h}$。$s_c$的逆是$s_{-c}$。由@thm:finv-composite，连续应用两次，得$g^{-1} = s_h \circ f^{-1} \circ s_{-k}$，即为
$$ g^{-1}(x) = f^{-1}(x - k) + h. $$
$g$的图像是$f$的图像向右平移$h$、向上平移$k$得到的。$g^{-1}$的图像是$f^{-1}$的图像向右平移$k$、向上平移$h$得到的。$y = x$这条直线把这两个平移方向互换了。
:::

## 自身就是其反函数的函数

有些机器会自我逆转。机器“改变符号”将 5 变为 $-5$，再将 $-5$ 变回 5。

::: proposition prop:finv-self (自反函数)
设函数$f$的定义域为$A$，对任意$x$∈$A$，都有$f(x)$∈$A$，且对任意$x$∈$A$，有$f(f(x)) = x$。则$f$是一一对应的，其值域为$A$，且$f^{-1} = f$。其图像关于直线$y = x$对称。
:::

::: proof
每一个$x$在$A$中等于$f(f(x))$，因此它是$f$的一个值。由于所有值都位于$A$内，函数$f$的值域是$A$。现在应用@prop:finv-check于$B = A$和$g = f$：两个条件都说明$f(f(x)) = x$。所以$f$是一一对应的且$f^{-1} = f$。最后一句话由@thm:finv-mirror得出。
:::

函数$x \mapsto -x$、$x \mapsto c - x$和$x \mapsto \frac1x$对于$x \ne 0$而言是它们的反函数。函数$f(x) = \frac{x + 1}{x - 1}$对于$x \ne 1$也是如此，这在第五章中你已见过。图@fig:finv-self展示了两个这样的图像。它们都关于直线$y = x$对称。

::: figure fig:finv-self {fig=s17-finv-self width=1}
（a）函数$y = \frac1x$的图像，（b）函数$y = \frac{x + 1}{x - 1}$的图像。每幅图像关于直线$y = x$（虚线）都是其镜像，因此每个函数都是其自身的反函数。
:::

::: example ex:finv-self-check (能撤销自身的函数)
证明函数$f(x) = \frac{2x + 5}{x - 2}$（其中$x \ne 2$）是其自身的反函数。

首先，$f(x) \ne 2$：方程 $\frac{2x + 5}{x - 2} = 2$ 给出 $2x + 5 = 2x - 4$，这不成立。所以 $f(x)$ 取不到。然后
$$ f(f(x)) = \frac{2 \cdot \frac{2x + 5}{x - 2} + 5}{\frac{2x + 5}{x - 2} - 2} = \frac{2(2x + 5) + 5(x - 2)}{(2x + 5) - 2(x - 2)} = \frac{9x}{9} = x. $$
在中间一步，我们将分子和分母同时乘以 $x - 2$。根据 @prop:finv-self，得 $f^{-1} = f$。
:::

::: pitfall pit:finv-composite-order (反函数的顺序)
$g \circ f$的逆是$f^{-1} \circ g^{-1}$，而不是$g^{-1} \circ f^{-1}$。对于$f(x) = x + 1$和$g(x) = 2x$，我们得到$(g \circ f)(x) = 2x + 2$，其逆是$\frac x2 - 1$。正确的行$f^{-1} \circ g^{-1}$给出$\frac x2 - 1$。错误的那一行$g^{-1} \circ f^{-1}$给出$\frac{x - 1}{2}$，它在每个$x$处都不同。
:::

::: check chk:finv-rules
1. 将$f(x) = \frac{x}{4} + 7$写成两台机器串联的一行，并从反向的机器行中求出$f^{-1}$。
2. 设 $f(x) = x^3$ 和 $g(x) = 2x - 1$。求 $(g \circ f)^{-1}$ 和 $(f \circ g)^{-1}$。
3. 证明$f(x) = 6 - x$是其自身的反函数。它的图像与直线$y = x$在哪里相交？
:::
