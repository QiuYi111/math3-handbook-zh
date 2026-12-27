---
title: 以离散随机变量为条件
---

抛一枚均匀硬币四次。设$X$为前两次抛掷中正面出现的次数，$Y$为四次抛掷中正面出现的总次数。游戏开始前，$Y$在$0, 1, 2, 3, 4$上的二项分布概率为$\frac{1}{16}, \frac{4}{16}, \frac{6}{16}, \frac{4}{16}, \frac{1}{16}$。现在朋友看了前两次抛掷，告诉你$X = 1$。你现在对$Y$知道些什么？

现在，值$Y = 0$已经不可能取到，$Y = 4$也不可能取到。已经出现一个正面，后两次抛掷会再出现 0、1 或 2 个正面，概率分别为$\frac14, \frac12, \frac14$。因此，在已知$X = 1$的条件下，变量$Y$取值 1、2、3 的概率分别为$\frac14, \frac12, \frac14$。这些数值也可以从第七章的联合概率质量函数中读出。在 16 个等可能的结果中，有 8 个满足$X = 1$。在这 8 个结果中，有 2 个满足$Y = 1$，4 个满足$Y = 2$，2 个满足$Y = 3$。每个概率都是$\mathbb{P}(Y = y \mid X = 1)$，即@def:conditional-probability意义上的条件概率。

@fig:ce-table展示了整个表格的计算过程。第$X = 1$行包含概率$\frac{2}{16}, \frac{4}{16}, \frac{2}{16}$，它们的和为边缘$p_X(1) = \frac{8}{16}$。将该行除以其总和，便可得到关于$Y$取值的新概率质量函数。

::: figure fig:ce-table {fig=p1-conditional-table width=1}
由表格得到的条件概率质量函数。（a）$X$（四次抛掷中前两次出现正面的次数）与$Y$（四次抛掷中所有出现正面的次数）的联合概率质量函数，以$\frac{1}{16}$为单位，边缘概率质量函数标在表边。（b）第$X = 1$行除以该行的和$p_X(1) = \frac12$：得到条件概率$\frac14, \frac12, \frac14$，其均值为 2。
:::

## 定义

::: definition def:conditional-pmf (条件概率质量函数)
设$X$和$Y$是同一概率空间上的离散随机变量，它们的联合概率质量函数为$p_{X,Y}$。设$x$是一个满足$p_X(x) > 0$的值。给定$X = x$时，$Y$的**条件概率质量函数**是函数
$$ p_{Y \mid X}(y \mid x) = \mathbb{P}(Y = y \mid X = x) = \frac{p_{X,Y}(x, y)}{p_X(x)} . $$
:::

::: lean def:conditional-pmf
:::

我们把 $p_{Y \mid X}(\cdot \mid x)$ 看作关于 $y$ 的函数，其中 $x$ 固定。

::: proposition prop:ce-conditional-pmf (条件概率质量函数是一个概率质量函数)
设 $p_X(x) > 0$。则对每个 $y$，有 $p_{Y \mid X}(y \mid x) \ge 0$，且 $\sum_y p_{Y \mid X}(y \mid x) = 1$，其中求和遍历 $Y$的所有取值。
:::

::: proof
每一项都是一个概率除以一个正数，所以都是非负的。当$Y$取不同值$y$时，事件$\{X = x, Y = y\}$两两互斥，它们的并是$\{X = x\}$。根据可数可加性，$\sum_y p_{X,Y}(x, y) = p_X(x)$；这就是@def:marginal的边缘分布公式。两边除以$p_X(x)$。
:::

::: lean prop:ce-conditional-pmf
:::

同样的证明还能得到更多结论。由@thm:conditional-is-probability可知，$A \mapsto \mathbb{P}(A \mid X = x)$是一个概率测度，并且$p_{Y \mid X}(\cdot \mid x)$是$Y$在这个测度下的概率质量函数。因此，第3章和第4章的所有规则都适用于条件分布，只需用$\mathbb{P}(\cdot \mid X = x)$代替$\mathbb{P}$。

定义给出了三个公式。它们是第2章关于将$\Omega$分割为事件$\{X = x\}$的规则。首先，乘法法则：
$$ p_{X,Y}(x, y) = p_X(x) \, p_{Y \mid X}(y \mid x) . $$
其次，全概率定律（@thm:total-probability）：
$$ p_Y(y) = \sum_x p_{Y \mid X}(y \mid x) \, p_X(x) . $$
第三，贝叶斯法则（@thm:bayes），它把给定$X$时$Y$的条件分布，转化为给定$Y$时$X$的条件分布：
$$ p_{X \mid Y}(x \mid y) = \frac{p_{Y \mid X}(y \mid x) \, p_X(x)}{\sum_{x'} p_{Y \mid X}(y \mid x') \, p_X(x')} \quad \text{when } p_Y(y) > 0 . $$
在许多模型中，我们首先知道条件分布和$X$的分布，联合分布则来自乘法法则。

::: example ex:ce-pmf-examples (条件概率质量函数)
1. 在四次抛掷中，@fig:ce-table的列$Y = 2$在$X = 0, 1, 2$处为$\frac{1}{16}, \frac{4}{16}, \frac{1}{16}$，总和为$\frac{6}{16}$。因此，在已知$Y = 2$的条件下，变量$X$取值 0、1、2 的概率分别为$\frac16, \frac23, \frac16$。四次抛掷中出现两个正面的情况，最常见的是每两次抛掷各出现一个正面。
2. 掷两个公平的骰子，设$X$为第一个骰子的点数，$S$为点数之和。已知$S = 4$时，剩下的可能结果是$(1, 3)$、$(2, 2)$和$(3, 1)$，每个的概率都是$\frac{1}{36}$。因此，当$x = 1, 2, 3$时，$p_{X \mid S}(x \mid 4) = \frac13$，其他情况下为 0。
3. 设$X$和$Y$相互独立（@def:independent-random-variables）。则$p_{X,Y}(x, y) = p_X(x) \, p_Y(y)$，所以$p_{Y \mid X}(y \mid x) = p_Y(y)$：关于$X$的信息不会改变$Y$的分布。
:::

一个反例说明了定义的局限性。设$X$为公平骰子的点数。则$p_{Y \mid X}(\cdot \mid 7)$没有意义：事件$\{X = 7\}$的概率为0，而除以0是未定义的。对于离散型$X$，这种情况无妨，因为这类值永远不会出现。第2节表明，当$X$具有密度时，这个问题就变得严重了。

## 给定一个值的条件期望

有了条件分布，就可以求它的均值。在四次抛掷中，给定$X = 1$时$Y$的条件分布的均值是$1 \cdot \frac14 + 2 \cdot \frac12 + 3 \cdot \frac14 = 2$。同样，给定$X = 0$时的均值是 1，给定$X = 2$时的均值是 3。

::: definition def:conditional-expectation-value (给定一个值的条件期望)
设$X$和$Y$是离散的，并设$p_X(x) > 0$。若$\sum_y |y| \, p_{Y \mid X}(y \mid x) < \infty$，则给定$X = x$时$Y$的条件期望是数
$$ \mathbb{E}[Y \mid X = x] = \sum_y y \, p_{Y \mid X}(y \mid x) . $$
:::

::: lean def:conditional-expectation-value
:::

它是@def:expectation-discrete在概率$\mathbb{P}(\cdot \mid X = x)$下的期望。所以它对$Y$是线性的，且无意识统计学家定律成立：当该级数绝对收敛时，$\mathbb{E}[h(Y) \mid X = x] = \sum_y h(y) \, p_{Y \mid X}(y \mid x)$。若$Y$有期望，则每个$\mathbb{E}[Y \mid X = x]$都存在，因为$|y| \, p_{Y \mid X}(y \mid x) \le |y| \, p_Y(y) / p_X(x)$。

对每个满足$p_X(x) > 0$的值$x$，我们得到一个数，所以结果是$x$的函数：
$$ g(x) = \mathbb{E}[Y \mid X = x] . $$
统计学家称$g$为$Y$对$X$的[回归函数]{.idx}，这个名字来自弗朗西斯·高尔顿；他在 1886 年绘制了儿子身高均值随父亲身高变化的图@galton1886。在四次抛掷中，$g(x) = x + 1$：已经出现的正面会保留，而还未抛的两次中还会再出现一个正面。反方向的函数是$\mathbb{E}[X \mid Y = y] = \frac{y}{2}$，它不是$g$的反函数。

::: example ex:ce-dice-max (两个骰子的最大值，已知第一个骰子的值)
掷两个公平的骰子，设$X$为第一个骰子的点数，$M$为两个点数中的较大值。已知$X = x$，第二个骰子小于$x$的概率是$\frac{x - 1}{6}$，此时$M = x$；等于$x$的概率是$\frac16$；其余情况为$y > x$，概率各为$\frac16$。所以
$$ \mathbb{E}[M \mid X = x] = x \cdot \frac{x}{6} + \sum_{y=x+1}^{6} \frac{y}{6} = \frac{x^2}{6} + \frac{42 - x(x + 1)}{12} = \frac{x^2 - x + 42}{12} . $$
这给出了$x = 1$时的$\frac{42}{12} = 3.5$，本应如此：此时$M$就是第二个骰子。对于$x = 6$，它给出$6$。
:::

## 例题：第一步分析法

许多期望通过对随机试验的第一步取条件更容易求出。连续抛一枚公平硬币，直到第一次出现正面，设$T$为抛掷次数，$X$为第一次抛掷的结果。已知$X = \text{head}$时，$T = 1$。已知$X = \text{tail}$时，在浪费一次抛掷后游戏重新开始，所以$T$与$1 + T'$同分布，其中$T'$是$T$的一个新的独立副本。记$m = \mathbb{E}[T]$，这给出
$$ \mathbb{E}[T \mid X = \text{head}] = 1, \qquad \mathbb{E}[T \mid X = \text{tail}] = 1 + m . $$
第3节证明了$\mathbb{E}[T]$是这两个数的加权平均，权重为$\mathbb{P}(X = \text{head}) = \mathbb{P}(X = \text{tail}) = \frac12$。所以$m = \frac12 \cdot 1 + \frac12 (1 + m)$，且$m = 2$。这个方法不需要级数，在级数难以处理的地方也适用，例如@exr:ce-two-heads。其中隐含着一个条件：方程$m = 1 + \frac{m}{2}$只有在$m < \infty$时才给出$m$。这里$T$的尾部为$\mathbb{P}(T > n) = 2^{-n}$，所以由@prop:tail-formula可知$m$是有限的。

::: pitfall pit:ce-row-not-column (除以对应的行和)
要对$X = x$取条件，应把$x$行除以该行的和$p_X(x)$，既不除以$p_Y(y)$，也不除以整个表格的和。快速检验：得到的数沿这一行相加必须等于 1。对每个固定的$x$，$p_{Y \mid X}(y \mid x)$是$y$的函数；而对固定的$y$，作为$x$的函数，它没有理由相加等于 1。
:::

::: check chk:ce-discrete
1. 在本节的四次抛掷中，求$Y$在$X = 0$下的条件分布，以及$X$在$Y = 3$下的条件分布。
2. 两个骰子的点数分别为$X$和$X'$，且$S = X + X'$。求$p_{X \mid S}(\cdot \mid 7)$和$\mathbb{E}[X \mid S = 7]$。
3. $\sum_x p_{Y \mid X}(y \mid x)$等于1吗？在@fig:ce-table上验证一下。
:::
