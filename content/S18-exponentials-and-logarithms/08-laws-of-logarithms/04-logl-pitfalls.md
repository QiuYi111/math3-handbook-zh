---
title: 常见误区及如何避免它们
---

对数法则简短，又很像其他运算的法则，所以很容易编出错误的法则。下面每条错误法则都有一个反例，大多数反例都用常用对数，因为1、10、100的常用对数分别是0、1、2。

## 和的对数

::: pitfall pit:logl-sum
“$\log(a + b) = \log a + \log b$。”这是错的。取$a = b = 10$，左边是$\log 20 \approx 1.301$，右边是$1 + 1 = 2$。积的法则讲的是$\log(ab)$，不是$\log(a + b)$。
:::

对数把积变成和，却根本没有关于和的法则。数$\log(a + b)$不能简单地用$\log a$和$\log b$表示。不过，和有时能变成积：$\log(a + b) = \log a + \log\left(1 + \frac{b}{a}\right)$，因为$a + b = a\left(1 + \frac{b}{a}\right)$。

只有当$a + b = ab$时，错误的法则和正确的法则才给出同一个数。图@fig:logl-sum比较了$\log(x + 2)$和$\log x + \log 2 = \log(2x)$。两条曲线只在一个点相交，即$x = 2$，那里$2 + 2 = 2 \cdot 2$。

::: figure fig:logl-sum {fig=s18-logl-sum width=0.75}
$y = \log(x + 2)$和$y = \log x + \log 2$的图像。它们只在$x = 2$处相交。在这点左侧，错误的法则给出的值偏小；在右侧，给出的值偏大。
:::

一个相关的错误是写成$\log(ab) = \log a \cdot \log b$。取$a = b = 10$，左边是2，右边是1。积的对数等于对数的和，绝不等于是对数的积。

## 对数的平方

$(\log x)^2$和$\log(x^2)$是两个不同的表达式。前者对对数本身平方，后者先平方再取对数；由幂法则，当$x > 0$时，$\log(x^2) = 2 \log x$。许多书把$(\log x)^2$写成$\log^2 x$。我们不采用这种写法，因为它很容易让人看错。

::: pitfall pit:logl-square
“$(\log x)^2 = 2 \log x$。”这在一般情况下是错的。取$x = 1000$，$(\log x)^2 = 9$，而$2 \log x = 6$。
:::

当$t = \log x$满足$t^2 = 2t$时，两个表达式相等，即当$t = 0$或$t = 2$时。也就是$x = 1$或$x = 100$。在这两个数之间，$(\log x)^2 < 2\log x$；在它们之外，$(\log x)^2 > 2\log x$。图@fig:logl-square给出了两条曲线。

::: figure fig:logl-square {fig=s18-logl-square width=0.85}
$y = (\log x)^2$和$y = \log(x^2) = 2 \log x$的图像，左图放大了靠近$x = 1$的部分，右图一直画到$x = 400$。它们在$x = 1$和$x = 100$处相交。对数的平方永远不是负数，但当$x < 1$时$2\log x < 0$。
:::

## 两个对数的商

::: pitfall pit:logl-quotient
“$\frac{\log a}{\log b} = \log \frac{a}{b}$”和“$\frac{\log a}{\log b} = \log a - \log b$”都是错的。取$a = 100$和$b = 10$，则$\frac{\log a}{\log b} = \frac21 = 2$，但$\log \frac{a}{b} = \log 10 = 1$。
:::

商$\frac{\log a}{\log b}$有它的意义，但含义不同：用换底公式，它等于$\log_b a$。所以$\frac{\log 100}{\log 10} = \log_{10} 100 = 2$，并且$\frac{\log 8}{\log 2} = \log_2 8 = 3$。同样，幂的法则不能约去商中的对数：$\frac{\log 8}{\log 2}$等于3，不是4。

| 表达式 | 等于 | 原因 |
|:--|:--|:--|
| $\log(ab)$ | $\log a + \log b$ | 积的法则 |
| $\log \frac{a}{b}$ | $\log a - \log b$ | 商的法则 |
| $\log a^r$ | $r \log a$ | 幂的法则 |
| $\frac{\log a}{\log b}$ | $\log_b a$ | 换底公式 |
| $\log(a + b)$，$(\log a)^2$ | 没有简单形式 | 无 |

## 符号与定义域

这些法则适用于正数。如果我们忘记这个条件，就可能得出错误的结论。表达式$\log(x^2)$对每一个$x \ne 0$都有定义，但$2 \log x$仅在$x > 0$时有定义。

::: proposition prop:logl-abs (平方的对数)
对每个非零实数$x \ne 0$和每个底数$b$，都有$\log_b(x^2) = 2 \log_b |x|$。
:::

::: proof
因为$x^2 = |x|^2$，且$|x| > 0$，所以由幂的法则得$\log_b(x^2) = \log_b |x|^2 = 2 \log_b |x|$。
:::

@fig:logl-abs展示了差异。函数$y = \log(x^2)$的图像有两个分支，分别位于$y$轴的两侧，关于$y$轴对称时，图像保持不变。函数$y = 2 \log x$的图像仅包含右半支。

::: figure fig:logl-abs {fig=s18-logl-abs width=0.75}
$y = \log(x^2)$的图像有两个分支，对应$x < 0$和$x > 0$。$y = 2\log x$（粗线）的图像仅表示右支。这两个函数在$x > 0$处相等，除此之外无其他公共点。
:::

合并对数时也要小心。当$x > 3$时，$\log x + \log(x - 3) = \log\left(x(x - 3)\right)$。右边在$x < 0$时也有定义，左边却没有。所以方程$\log x + \log(x - 3) = 1$和方程$\log\left(x(x-3)\right) = 1$的解不一样。第二个方程给出$x^2 - 3x - 10 = 0$，所以$x = 5$或$x = -2$。第一方程只有$x = 5$这一个解。第9章会解这类方程，并且总会在最后检查定义域。

::: check chk:logl-pitfalls
1. $\log 2 + \log 3 = \log 5$对吗？给出正确的右边。
2. 计算 $(\log 0.01)^2$ 和 $\log(0.01^2)$。
3. 计算$\frac{\log 81}{\log 3}$和$\log \frac{81}{3}$，结果保留三位小数。哪一个是整数？为什么？
4. 对哪些$x$，$\log(x^2) = 2 \log x$成立？
:::
