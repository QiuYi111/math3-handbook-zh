---
title: 一条没有点的曲线
---

设$k$是一个域，并设$f_1, \dots, f_m \in k[x_1, \dots, x_n]$。这些多项式的公共零点是指满足$f_1(a) = \dots = f_m(a) = 0$的点$a \in k^n$。按 A4 的记号，@def:noeth-variety，公共零点构成理想$J = (f_1, \dots, f_m)$的簇$V(J)$。它什么时候为空？

## 证书

一个原因是纯粹代数性的。假设存在多项式 $g_1, \dots, g_m$ 与
$$ 1 = g_1 f_1 + g_2 f_2 + \dots + g_m f_m . $$ {#eq:nlst-certificate}
在公共零点$a$处，右边应为$0$，而左边为$1$。所以没有公共零点。我们称@eq:nlst-certificate为该方程组无解的证书。它存在当且仅当$J$是整个环。

例如，$f_1 = xy - 1$和$f_2 = x$没有公共零点，且
$$ 1 = (-1) \cdot (xy - 1) + y \cdot x . $$ {#eq:nlst-first-certificate}

每一个无解的系统都有一个吗？换句话说，每一个真理想$J$都有$V(J) \neq \emptyset$吗？

## 在实数范围内，答案是否定的。

设$f = x^2 + y^2 + 1$在$\mathbb{R}[x, y]$中。对$f$的任一非零倍式，其总次数至少为$2$，所以$1 \notin (f)$，该理想是真理想。但对所有实数$a$和$b$，都有$f(a, b) \geq 1$，故$V(f) = \emptyset$（@fig:nlst-opening，左）。

在$\mathbb{C}$上有很多零点，因为对每个$a \in \mathbb{C}$，$y^2 = -1 - a^2$都有解$y$。

只含一个变量的情形表明，需要对域施加某种条件。如果$k$不是代数闭域，就存在非常数的$f \in k[x]$，它在$k$中没有根（A5，@def:aclo-closed）。于是$(f)$是$k[x]$的真理想，且在$k$中没有零点。零点定理（Nullstellensatz）说明，在任意多个变量的情形下，这一个条件就足够了。

## 点与极大理想

$V(J)$中的点$a$给出一个理想，它包含$J$，即所有在点$a$处为零的多项式构成的理想。这个理想是满射的求值同态$k[x_1, \dots, x_n] \to k$，$f \mapsto f(a)$的核，因此是极大理想。若$J$是真理想，则它包含于某个极大理想$\mathfrak{m}$中（A4，@prop:rquo-maximal-exists）。要找到$J$的一个零点，只需知道$\mathfrak{m}$来自某个点。商环$K = k[x_1, \dots, x_n]/\mathfrak{m}$是一个域，包含$k$，并且作为环由$k$和变量的像$a_1, \dots, a_n$生成。点$(a_1, \dots, a_n) \in K^n$是$J$的公共零点，但其坐标在更大的域$K$中。一切都取决于$K$能有多大。

下一节证明$K$是$k$的有限扩张。

::: check chk:nlst-opening
1. 找出一个证明确保$x^2 + y^2 - 1$和$x^2 + y^2 - 4$在$\mathbb{Q}$上没有公共零点的证书。
2. 证明$x^2 + y^2 - 1$与$x - 2$没有共同的实数零点。是否存在具有实系数的证书？
3. 找出$\mathbb{Q}[x]$的一个在$\mathbb{Q}$中没有零点的真理想，再找出$\mathbb{F}_2[x]$的一个在$\mathbb{F}_2$中没有零点的真理想。
:::
