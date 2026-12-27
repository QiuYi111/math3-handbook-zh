---
title: 零指数和负指数
---

从右往左看一行2的幂：$16, 8, 4, 2$。每向左一步就除以2。按同样的规律继续，接下来的数是$1, \frac{1}{2}, \frac{1}{4}, \frac{1}{8}$。指数每步减1：$4, 3, 2, 1$，然后是$0, -1, -2, -3$（@fig:exp-ladder）。因此这个规律提示$2^0 = 1$、$2^{-1} = \frac{1}{2}$、$2^{-2} = \frac{1}{4}$和$2^{-3} = \frac{1}{8}$。

::: figure fig:exp-ladder {fig=s15-exp-ladder width=1}
从$2^{-3}$到$2^4$的2的幂。每向右一步就乘以2，指数加1。每向左一步就除以2，指数减1。从$2^1$到$2^0$这一步得到$2 \div 2 = 1$。
:::

但规律不是证明。@def:exp-power没有给$2^0$或$2^{-3}$任何意义：我们无法把0个因数相乘，也无法把$-3$个因数相乘。所以我们可以自由选择它的意义。我们选择的含义要使指数法则仍然成立。

## 为什么$a^0$必须等于1

假设$a \ne 0$，且乘法法则$a^m a^n = a^{m+n}$对$n = 0$也成立。那么$a^1 \cdot a^0 = a^{1+0} = a^1$，所以$a \cdot a^0 = a$。两边除以$a$，这是允许的，因为$a \ne 0$。我们得到$a^0 = 1$。所以只有一种选择能让乘法法则成立。

::: definition def:exp-zero (零指数)
对于每个数$a \ne 0$，**零指数**幂是
$$ a^0 = 1. $$
:::

所以$5^0 = 1$，$(-3)^0 = 1$，$\left(\frac{2}{7}\right)^0 = 1$。底数必须不等于0；式子$0^0$在@rem:exp-zero-zero中讨论。

## 为什么$a^{-n}$必须等于$\frac{1}{a^n}$

仍设$a \ne 0$，并设$n \ge 1$是一个整数。如果乘幂法则对指数$n$和$-n$成立，那么$a^n \cdot a^{-n} = a^{n + (-n)} = a^0 = 1$。两边除以$a^n$，它不为 0，就得到$a^{-n} = \frac{1}{a^n}$。这里同样只有一个选择。

::: definition def:exp-negative (负指数)
设$a \ne 0$，并设$n \ge 1$是一个整数。以**负指数** $-n$为指数的幂是
$$ a^{-n} = \frac{1}{a^n}. $$
:::

所以，负指数表示幂的倒数。@fig:exp-halving的两行用面积表示同样的数：一个单位正方形，分别连续对折一次、两次和三次。

::: figure fig:exp-halving {fig=s15-exp-halving width=0.95}
一个单位正方形不断对折。阴影部分的面积分别是$2^{-1} = \frac{1}{2}$、$2^{-2} = \frac{1}{4}$和$2^{-3} = \frac{1}{8}$。在@fig:exp-opening中，折纸的上表面也有同样的变化。
:::

::: example ex:exp-negative
(a) $2^{-3} = \frac{1}{2^3} = \frac{1}{8}$.

(b) $10^{-2} = \frac{1}{100} = 0.01$.

(c) $(-4)^{-1} = \frac{1}{-4} = -\frac{1}{4}$.

(d) $\left(\frac{2}{3}\right)^{-2} = \frac{1}{\left(\frac{2}{3}\right)^2} = \frac{1}{\frac{4}{9}} = \frac{9}{4}$.

（e）当$x \ne 0$时，$\frac{1}{x^{-5}} = \frac{1}{\frac{1}{x^5}} = x^5$。
:::

（d）部分给出一个简便方法：分数的负指数等于它的倒数取正指数，即当$a, b \ne 0$时，$\left(\frac{a}{b}\right)^{-n} = \left(\frac{b}{a}\right)^n$。（e）部分说明，带负指数的因数可以从分母移到分子，同时指数的符号改变。

::: pitfall pit:exp-negative-sign ($2^{-3}$是一个负数吗？)
不对。负号在指数位置，而不是数前面。$2^{-3} = \frac{1}{8}$是正数，它不是$-8$也不是$-6$。正数的任何次幂都是正数。
:::

::: remark rem:exp-zero-zero (0的乘方)
对于$n \ge 1$，$0^n = 0$。但$0^{-1}$将等于$\frac{1}{0}$，这没有意义，因此0没有负幂。对于$0^0$，上述论证不成立：从$0 \cdot 0^0 = 0$无法得到$0^0$，因为我们不能除以0。本书不使用$0^0$。后来的书籍有时同意$0^0 = 1$，因为这样可以简化一些公式。这种约定是一种选择，而不是我们能够证明的事实。
:::

## 整数指数的法则

这些定义是为了让乘法法则在两个特殊情形下成立。现在我们证明这五条定律对所有整数指数都成立。回想一下，整数就是这些数：$\ldots, -2, -1, 0, 1, 2, \ldots$（S10，第一章）。

首先看一个简单事实，后面每种情况都会用到它。

::: lemma lem:exp-reciprocal (一个幂的倒数)
设 $a \ne 0$。则 $a^{-k} = \frac{1}{a^k}$对每个整数 $k$成立。
:::

::: proof
分三种情况。若$k \ge 1$，这就是@def:exp-negative。若$k = 0$，由@def:exp-zero，两边都等于1。若$k \le -1$，令$j = -k$，于是$j \ge 1$。由@def:exp-negative，得$a^{k} = a^{-j} = \frac{1}{a^j}$。所以$a^j = \frac{1}{a^k}$，且$a^{-k} = a^{j} = \frac{1}{a^k}$。
:::

::: theorem thm:exp-laws-integers (整数指数的幂的运算法则)
设$a \ne 0$和$b \ne 0$，又设$m$和$n$是整数。则
$$ a^m a^n = a^{m+n}, \qquad \frac{a^m}{a^n} = a^{m-n}, \qquad \left(a^m\right)^n = a^{mn}, \qquad (ab)^n = a^n b^n, \qquad \left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}. $$
:::

::: proof
我们逐条证明这些定律。

乘法法则。若$m \ge 1$和$n \ge 1$，这就是@prop:exp-product。若有一个指数是0，比如$n = 0$，那么$a^m a^0 = a^m \cdot 1 = a^m = a^{m+0}$。若两者都是负数，令$m = -p$，$n = -q$，其中$p, q \ge 1$。那么
$$ a^m a^n = \frac{1}{a^p} \cdot \frac{1}{a^q} = \frac{1}{a^p a^q} = \frac{1}{a^{p+q}} = a^{-(p+q)} = a^{m+n}. $$
最后一种情况是一个正指数、一个负指数，比如$m = p \ge 1$和$n = -q$，其中$q \ge 1$。那么$a^m a^n = \frac{a^p}{a^q}$。若$p > q$，由@prop:exp-quotient得这就是$a^{p-q}$。若$p = q$，它就是$1 = a^0$。若$p < q$，则由@prop:exp-quotient得$\frac{a^q}{a^p} = a^{q-p}$，所以$\frac{a^p}{a^q} = \frac{1}{a^{q-p}}$，由@def:exp-negative可知这就是$a^{p-q}$。每种情况下都得到$a^{p-q} = a^{m+n}$。

商的法则。由@lem:exp-reciprocal得$\frac{1}{a^n} = a^{-n}$。所以$\frac{a^m}{a^n} = a^m a^{-n} = a^{m + (-n)} = a^{m-n}$，这是由乘法法则得到的。

幂的幂。若$n \ge 1$，则$\left(a^m\right)^n$是$n$个因式$a^m$的乘积，所以由乘法法则（用了$n - 1$次）得$a^{m + m + \ldots + m} = a^{mn}$。若$n = 0$，两边都等于1。若$n = -q$且$q \ge 1$，则由@lem:exp-reciprocal得$\left(a^m\right)^{-q} = \frac{1}{\left(a^m\right)^q} = \frac{1}{a^{mq}} = a^{-mq} = a^{mn}$。

积的幂。当$n \ge 1$时，这就是@prop:exp-product-base；当$n = 0$时，两边都是1。当$n = -q$且$q \ge 1$时，$(ab)^{-q} = \frac{1}{(ab)^q} = \frac{1}{a^q b^q} = \frac{1}{a^q} \cdot \frac{1}{b^q} = a^{-q} b^{-q}$。

商的幂。把$\frac{a}{b} = a \cdot b^{-1}$写出来。由积的幂和幂的幂，得$\left(a b^{-1}\right)^n = a^n \left(b^{-1}\right)^n = a^n b^{-n} = \frac{a^n}{b^n}$。
:::

这个定理有一个有用的推论。@prop:exp-quotient中我们要求$m > n$。现在这个条件去掉了：$\frac{a^3}{a^5} = a^{-2} = \frac{1}{a^2}$，以及$\frac{a^4}{a^4} = a^0 = 1$。两个结果都和我们约去因式得到的结果一致。

::: example ex:exp-integer-laws
化简$x, y \ne 0$，结果只保留正指数。

(a) $x^{-3} \cdot x^5 = x^{2}$.

(b) $\left(x^{-2}\right)^3 = x^{-6} = \frac{1}{x^6}$.

(c) $\frac{x^2 y^{-1}}{x^{-3} y^2} = x^{2 - (-3)} y^{-1 - 2} = x^5 y^{-3} = \frac{x^5}{y^3}$.

(d) $\left(\frac{2x^{-1}}{y^2}\right)^{-2} = \frac{2^{-2} x^{2}}{y^{-4}} = \frac{x^2 y^4}{4}$.
:::

::: example ex:exp-compute-integer
不用计算器计算$\frac{6^{-2} \cdot 4^3}{2^5 \cdot 3^{-3}}$。把每个底数写成质数的乘积：$6^{-2} = 2^{-2} 3^{-2}$和$4^3 = \left(2^2\right)^3 = 2^6$。于是原式等于
$$ \frac{2^{-2} \cdot 3^{-2} \cdot 2^6}{2^5 \cdot 3^{-3}} = 2^{-2 + 6 - 5} \cdot 3^{-2 - (-3)} = 2^{-1} \cdot 3^{1} = \frac{3}{2}. $$
:::

::: check chk:exp-zero-negative
1. 计算 $7^0$、$3^{-2}$、$(-2)^{-3}$ 和 $\left(\frac{1}{5}\right)^{-2}$。
2. 只保留正指数，写出：$a^{-4} b^{2}$和$\frac{1}{c^{-3}}$（其中$a, b, c \ne 0$）。
3. 化简$\frac{x^{-2} \cdot x^{7}}{x^{3}}$，其中$x \ne 0$。
4. 一个学生说：“$2^0 = 0$，因为有0个因数就什么也没有。”你会怎么回答？
:::
