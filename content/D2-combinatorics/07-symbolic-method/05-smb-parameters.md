---
title: 参数
---

按大小计数告诉我们有多少个对象。我们常常还想知道一个典型对象是什么样子：一个组合有多少部分，或一棵树有多少叶子。第二个变量$u$记录这样的参数。构造的词典可推广到二元变量的级数，关于$u$的导数给出该参数的均值和方差。

## 双变量生成函数

::: definition def:smb-bgf (双变量生成函数) {lean="none: this library has the series only for a class with finitely many objects in all"}
设$\mathcal{A}$为一个类，设$\chi$是从$\mathcal{A}$到整数$k \ge 0$的函数，称为参数。设$a_{n,k}$为大小为$n$且$\chi = k$的对象个数。由$\mathcal{A}$和$\chi$确定的**二元生成函数**是
$$ A(x, u) = \sum_{\alpha \in \mathcal{A}} x^{\lvert \alpha \rvert} u^{\chi(\alpha)} = \sum_{n, k \ge 0} a_{n,k} \, x^n u^k . $$ {#eq:smb-bgf}
:::

大小为$n$的对象只有有限多个，所以$x^n$的系数是多项式$A_n(u) = \sum_k a_{n,k} u^k$，并且$A(x, 1) = A(x)$。为了求出$A(x, u)$，标记$\chi$所计数的部分。每个这样的部分除权重$x$外，还带上权重$u$。当$\chi$在和、积或序列的各组成部分上累加时，若把$x^{\lvert \alpha \rvert}$换成$x^{\lvert \alpha \rvert} u^{\chi(\alpha)}$，@thm:smb-sum-product和@thm:smb-sequence的证明仍然成立。

例如，一个组合是由部分构成的序列。为了数部分，用$u$标记每个部分：
$$ C(x, u) = \frac{1}{1 - u \frac{x}{1 - x}} = \sum_{k \ge 0} u^k \frac{x^k}{(1 - x)^k} . $$ {#eq:smb-composition-bgf}
$x^n u^k$的系数是$\binom{n-1}{k-1}$，即@prop:smb-compositions的个数。同样，带有每个字母 1 的标记的$\{0, 1\}$上的单词，其级数为$1/(1 - x - ux)$，$x^n u^k$的系数是$\binom{n}{k}$。

## 纳拉亚纳数

::: definition def:smb-narayana (纳拉亚纳数)
对于$n \ge 1$和$1 \le k \le n$，**纳拉亚纳数**$N(n, k)$是具有$n$条边和$k$个叶子的平面树的棵数。叶子是没有孩子的顶点。
:::

::: lean def:smb-narayana
:::

在@thm:invol-catalan-bijections的轮廓图中，一片叶子是一个下降步紧接着返回步，即达克路径的一个峰$UD$。所以$N(n, k)$也计数半长为$n$且有$k$个峰的达克路径，如@exr:invol-narayana-count所示。@fig:smb-narayana画出了具有 4 条边的 14 棵平面树，并按叶子数分类。

::: figure fig:smb-narayana {fig=d2-smb-narayana width=1.0}
具有 4 条边的 14 棵平面树，按叶子数从 1 到 4 排成四行。每行有$1, 6, 6, 1$棵树，即纳拉亚纳数$N(4, k)$。叶子已着色。
:::

用$x$表示顶点、用$u$表示叶子，则一棵平面树是一个叶子，或者是一个根带一个非空的树序列。所以
$$ P(x, u) = xu + x \frac{P(x, u)}{1 - P(x, u)} , $$ {#eq:smb-narayana-bgf}
并且@exr:smb-narayana-bgf由这个方程计算出前几行。第 1 章的循环引理给出了闭式公式。

::: proposition prop:smb-narayana (纳拉亚纳公式) {lean="none: needs a bijection or Lagrange inversion"}
对于$n \ge 1$和$1 \le k \le n$，
$$ N(n, k) = \frac{1}{n} \binom{n}{k} \binom{n}{k-1} . $$ {#eq:smb-narayana}
:::

::: proof
我们计数有$k$个峰的达克路径。设$W$为由$n + 1$个字母$U$和$n$个字母$D$组成的单词的集合，并把每个单词放在一个有$2n + 1$个位置的圆周上读。一个圆周单词中，$U$的极大连续段数与$D$的极大连续段数相同，两者沿圆周交替出现；循环峰是某段$U$与下一段$D$相接的位置。设$W_k$为有$k$个循环峰的单词的集合。

计数一个单词与它的一个连续段配对，该单词属于$W_k$，该连续段是$k$个$U$的连续段之一。从被标记的连续段开始，沿圆周读。由此得到把$n + 1$分成$k$部分的一个组合，即各段$U$的长度；以及把$n$分成$k$部分的一个组合，即各段$D$的长度。再加上被标记的连续段的位置（从 0 到$2n$），这些数据确定这个配对，且每种数据的选择都出现。所以由@prop:smb-compositions可知，
$$ k \, \lvert W_k \rvert = (2n + 1) \binom{n}{k-1} \binom{n-1}{k-1} . $$
旋转不改变循环峰。由循环引理（@thm:invol-cycle-lemma）且总和为 1，每个单词在其$2n + 1$个旋转中恰好有一个好旋转。所以这些旋转是互不相同的单词，因为如果一个单词等于它的某个旋转，它就会有不止一个好旋转。正如证明@cor:invol-catalan-third-proof时那样，好单词就是形如$UP$且$P$为达克路径的单词，而$W_k$中的好单词有$\lvert W_k \rvert/(2n + 1)$个。单词$UP$的循环峰数与$P$的峰数相同。它以$U$开头、以$D$结尾，所以首尾相接处不是峰，且$P$的第一个字母是$U$。所以
$$ N(n, k) = \frac{1}{k} \binom{n}{k-1} \binom{n-1}{k-1} = \frac{1}{n} \binom{n}{k} \binom{n}{k-1} , $$
因为 $\frac{1}{k} \binom{n-1}{k-1} = \frac{1}{n} \binom{n}{k}$。
:::

这个公式在$k \mapsto n + 1 - k$下对称，正如@fig:smb-narayana的这一行$1, 6, 6, 1$一样。第$n$行的和是$C_n$。

## 均值与方差

固定$n$，满足$a_n > 0$，并随机选取一个大小为$n$的对象，每个对象的概率为$1/a_n$。这是 D1 第 15 章意义下的有限概率空间，$\chi$是它上面的随机变量。它的期望和方差由$A(x, u)$关于$u$的导数得到，每次只取一个系数。

::: theorem thm:smb-mean-variance (由导数求均值和方差) {lean="none: this library has it only for a class with finitely many objects in all"}
设$A_u$和$A_{uu}$分别为$A(x, u)$在$u$处的一阶和二阶导数。则
$$ \mathbb{E} \chi = \frac{[x^n] A_u(x, 1)}{a_n} , \qquad \mathbb{E} \bigl( \chi (\chi - 1) \bigr) = \frac{[x^n] A_{uu}(x, 1)}{a_n} , $$ {#eq:smb-mean}
和 $\operatorname{Var} \chi = \mathbb{E} \bigl( \chi(\chi - 1) \bigr) + \mathbb{E} \chi - (\mathbb{E} \chi)^2$。
:::

::: proof
$A_u$中 $x^n$ 的系数是 $A_n'(u) = \sum_k k \, a_{n,k} u^{k-1}$，在 $u = 1$ 处等于 $\sum_k k \, a_{n,k}$。每个满足 $\chi = k$ 的对象，其概率都是 $1/a_n$，所以这个和等于 $a_n \mathbb{E} \chi$。同样可得 $A_n''(1) = \sum_k k(k - 1) a_{n,k}$。最后，$\operatorname{Var} \chi = \mathbb{E}(\chi^2) - (\mathbb{E} \chi)^2$，且 $\chi^2 = \chi(\chi - 1) + \chi$。
:::

对于组成的分量个数，@eq:smb-composition-bgf给出
$$ C_u(x, 1) = \frac{\frac{x}{1 - x}}{\bigl( 1 - \frac{x}{1 - x} \bigr)^2} = \frac{x (1 - x)}{(1 - 2x)^2} , $$
其$x^n$的系数为$n 2^{n-1} - (n - 1) 2^{n-2} = (n + 1) 2^{n-2}$。除以$2^{n-1}$，平均部分数为$(n + 1)/2$。@exr:smb-parts-variance求出方差$(n - 1)/4$。因此，典型组成$n$的部分数量约为$n/2$，在$\sqrt{n}/2$的几倍范围内。@fig:smb-parameter展示了$n = 20$的分布。

::: figure fig:smb-parameter {fig=d2-smb-parameter width=0.8}
20 的分拆成 $k$ 个部分的组成有 $\binom{19}{k-1}$ 个，其中 $k = 1, \dots, 20$ 表示用竖线分隔。$10.5$ 是均值，虚线标出这个均值；阴影带表示均值两侧各一个标准差 $\sqrt{19}/2 \approx 2.18$ 的范围。
:::

这些条形图对应二项分布：一个组成就是选择在哪里切分，$n - 1$ 个间隙中每个都要决定切或不切。@thm:smb-mean-variance的方法不需要这样的图。它适用于平面树的叶子（@exr:smb-mean-leaves），在第 11 章中还适用于分布没有简单公式的参数。

::: check chk:smb-parameters
1. 求以 $\{a, b, c\}$ 为字母表、每个字母 $a$ 都带标记的词的双变量级数，以及长度为 $n$ 的词中字母 $a$ 的平均个数。
2. 用@eq:smb-narayana计算 $k = 1, \dots, 5$ 的 $N(5, k)$，并验证它们的和是 $C_5$。
3. 在组成的级数中，$C(x, -1)$ 计数的是什么？
:::
