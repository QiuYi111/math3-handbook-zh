---
title: 例子
---

一个向量空间需要一个集合、一种加法、一种数乘、一个零向量和负向量，并且必须满足八条规则。下面每个例子中，运算都作用于对象所携带的数：矩阵元素、多项式系数或函数值。这些规则成立，是因为它们在实数上成立。本节逐一介绍本卷后面会用到的例子。

## 列表与表格

空间$\mathbb{R}^n$是第一个例子，见@prop:vector-arithmetic。大小为$m \times n$的矩阵构成的集合$\mathbb{R}^{m \times n}$是第二个例子。同型矩阵逐项相加，一个数乘要乘每个元素（@sec:matrices-as-maps）。零向量是零矩阵，$A = [a_{ij}]$的负向量是$-A = [-a_{ij}]$。八条规则在$mn$个位置上各自就是实数的一条规则。事实上，一个$m \times n$矩阵就是一个排成长方形的、含$mn$个数的列表，运算并不关心它的形状。作为向量空间，$\mathbb{R}^{2 \times 3}$是$\mathbb{R}^6$，只是把元素排成了两行。

矩阵乘法此处不涉及。向量空间中没有两个向量的乘积，当我们把矩阵当作向量处理时，只使用它们的和与数乘。

## 多项式

对于一个整数$n \ge 0$，设$\mathcal{P}_n$为多项式集合
$$ p(x) = a_0 + a_1 x + a_2 x^2 + \dots + a_n x^n $$
其中实系数$a_0, \dots, a_n$。$p$的次数是最大的$k$，满足$a_k \neq 0$，所以$\mathcal{P}_n$包含次数不超过$n$的所有多项式以及零多项式（其系数全为0）。两个多项式按系数相加，一个数则乘每个系数：
$$ (p + q)(x) = (a_0 + b_0) + (a_1 + b_1)x + \dots + (a_n + b_n)x^n, \qquad (cp)(x) = ca_0 + ca_1 x + \dots + ca_n x^n . $$
和与倍数仍在$\mathcal{P}_n$中。$\mathcal{P}_n$中的多项式由它在$\mathbb{R}^{n+1}$中的系数列表$(a_0, a_1, \dots, a_n)$唯一确定，而这两种运算对列表的作用与$\mathbb{R}^{n+1}$中的运算相同。所以$\mathcal{P}_n$中八条规则成立，因为它们在$\mathbb{R}^{n+1}$中成立，从而$\mathcal{P}_n$是向量空间。

::: example ex:polynomial-sum (多项式的和)
取$\mathcal{P}_2$中的$p(x) = 1 + x - x^2$和$q(x) = -2 + x^2$。它们的和是$(p + q)(x) = -1 + x$，这是一个一次多项式，仍在$\mathcal{P}_2$中。用系数列表表示，这个和是$(1, 1, -1) + (-2, 0, 1) = (-1, 1, 0)$。在@fig:polynomial-space的图(a)中画出了三条曲线。在每一点$x$处，$p + q$的纵坐标是$p$和$q$纵坐标之和。
:::

::: figure fig:polynomial-space {fig=a1-polynomial-space width=0.95}
多项式作为向量。(a) 抛物线$p(x) = 1 + x - x^2$和$q(x) = -2 + x^2$相加得到直线$p + q$，它也在$\mathcal{P}_2$中。(b) $2p$、$p/2$和$-p$分别把$p$的图像沿$x$轴方向上下拉伸。
:::

所有次数任意的多项式构成的集合$\mathcal{P}$也是向量空间。$\mathcal{P}$中的两个多项式各自的次数至多为某个$n$中的$n$，所以它们都在$\mathcal{P}_n$中，可以在那里相加并验证规则。每个$\mathcal{P}_n$都包含在$\mathcal{P}$中，并且$\mathcal{P}_0 \subseteq \mathcal{P}_1 \subseteq \mathcal{P}_2 \subseteq \cdots$。$\mathcal{P}$不可能伪装成任何$k$下的$\mathbb{R}^k$：第5章会说明它太大了，不可能做到。

## 函数

多项式的系数给出了一种相加的方法，而函数值给出了另一种方法。和函数$p + q$在$x$处的值是$p(x) + q(x)$。这种方法对任何实值函数都适用，不限于多项式。设$S$为一个集合。用$\mathcal{F}(S)$表示从$S$到$\mathbb{R}$的所有函数$f$构成的集合。对$\mathcal{F}(S)$中的$f$和$g$以及实数$c$，和$f + g$与数乘$cf$是取值如下的函数：
$$ (f + g)(s) = f(s) + g(s), \qquad (cf)(s) = c\,f(s) \qquad \text{for each } s \text{ in } S. $$ {#eq:pointwise}
我们说这两种运算是逐点进行的。$\mathcal{F}(S)$的零元是零函数，它在每一点的取值都是0；$f$的负元是函数$-f$，它的值是$(-f)(s) = -f(s)$。

::: proposition prop:function-space (函数构成向量空间)
对每个集合$S$，函数集合$\mathcal{F}(S)$（从$S$到$\mathbb{R}$的函数），配以运算@eq:pointwise、零函数和负元$-f$，构成一个向量空间。
:::

::: proof
@eq:pointwise的和与倍数仍是$S$到$\mathbb{R}$的函数，所以仍在$\mathcal{F}(S)$中。两个函数在每一点取值都相同时才相等。因此每条规则都变成每一点$s$处的取值陈述，而在那里它是实数规则。例如，规则7要求$c(f + g) = cf + cg$。在点$s$处，左边取值$c\,(f(s) + g(s))$，右边取值$c\,f(s) + c\,g(s)$，由实数的分配律它们相等。点$s$处的规则3是$f(s) + 0 = f(s)$，规则4是$f(s) + (-f(s)) = 0$。其余规则同理。
:::

这个命题对任意集合$S$成立，无论大小。当$S = \{1, 2, \dots, n\}$时，$S$上的函数就是$n$个值的列表，而@sec:r-n已经用这种方式看待$\mathbb{R}^n$中的向量。这时运算@eq:pointwise就是$\mathbb{R}^n$的运算，所以$\mathbb{R}^n$是$\mathcal{F}(\{1, \dots, n\})$。当$S$是区间$[0, 1]$时，一个向量就是整个区间上的函数，它的图像是一条曲线。@fig:function-space把这两种情况放在一起对比。

::: figure fig:function-space {fig=a1-function-space width=0.95}
函数空间中的两个向量。(a) 集合$\{1, 2, 3\}$上的函数有三个值：2、$-1$和 1.5，所以它就是$\mathbb{R}^3$中的向量$(2, -1, 1.5)$。(b) 区间$[0, 1]$上的函数$f$在每个点都有一个值。这样的点有无穷多个。倍数$2f$把每个值都变成原来的两倍。
:::

同样地，$\mathbb{R}^{m \times n}$就是$\mathcal{F}(S)$，这里集合$S$中的数对$(i, j)$满足$1 \le i \le m$和$1 \le j \le n$。$\mathcal{P}_n$包含在$\mathcal{F}(\mathbb{R})$中，因为多项式是实数轴上的函数。两个不同的多项式会在某一点取不同的值，所以按系数相加和按函数值相加这两种方式得到的是同一个多项式。

## 数列

一个实数序列$(a_0, a_1, a_2, \dots)$是定义在集合$\{0, 1, 2, \dots\}$上的函数：它将$k$映射到$a_k$。由@prop:function-space可知，这些序列构成一个向量空间。序列逐项相加，一个数乘以每一项，如图@fig:spaces-opening的第三幅图所示。一个序列是一个具有无穷多个分量的向量。

::: example ex:fibonacci-sum (具有斐波那契规则的数列)
斐波那契数列 $(0, 1, 1, 2, 3, 5, 8, 13, \dots)$ 和卢卡斯数列 $(2, 1, 3, 4, 7, 11, 18, 29, \dots)$ 都遵循相同的规则
$$ a_{k+2} = a_{k+1} + a_k \qquad \text{for } k = 0, 1, 2, \dots $$ {#eq:fibonacci-rule}
它们的和是 $(2, 2, 4, 6, 10, 16, 26, 42, \dots)$，也遵循同样的规则：$4 = 2 + 2$，$6 = 4 + 2$，$10 = 6 + 4$。这并非偶然。如果 $\mathbf{a}$ 和 $\mathbf{b}$ 遵循 @eq:fibonacci-rule，那么
$$ a_{k+2} + b_{k+2} = (a_{k+1} + a_k) + (b_{k+1} + b_k) = (a_{k+1} + b_{k+1}) + (a_k + b_k), $$
所以$\mathbf{a} + \mathbf{b}$也满足它。同样，$c\mathbf{a}$也满足它，零序列也是如此。
:::

满足@eq:fibonacci-rule的数列在两个运算下是封闭的。下一节将证明，这样的集合本身就是一个向量空间，无需再次验证八条规则。对于齐次方程组$A\mathbf{x} = \mathbf{0}$（@prop:homogeneous-closed）的解集也是如此。在每种情况下，该集合都包含在一个更大的向量空间之中，并且在运算下是封闭的。这类集合是@sec:subspaces的研究对象。

本书的Lean库把$\mathcal{F}(S)$写成Lean函数的类型`S → ℝ`。Mathlib已把它定义为$\mathbb{R}$上的模，运算为@eq:pointwise；与之对应的定理由这个模推出八条规则。

::: lean prop:function-space
:::

::: check chk:examples
1. 在$\mathcal{P}_3$中计算$2(1 - x + x^3) - 3(x - x^2)$。它在$\mathbb{R}^4$中的系数列表是什么？
2. 设$S = \{a, b\}$，一个有两个点的集合。第一章中的哪个空间是$\mathcal{F}(S)$的伪装？
3. 序列 $(1, 3, 4, 7, 11, \dots)$满足 @eq:fibonacci-rule。将其表示为斐波那契序列的倍数与卢卡斯序列的倍数之和。
:::
