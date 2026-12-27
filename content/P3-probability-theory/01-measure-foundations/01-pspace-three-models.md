---
title: 一枚硬币的三种模型
---

一枚公平硬币反复抛掷。P1研究的是前$n$次抛掷，这是一个有$2^n$种结果的有限空间。“会出现正面吗？”和“正面的频率会趋于$\frac12$吗？”这类问题，需要一个能容纳整个序列的概率空间。本节建立三个这样的空间，并证明它们一致。

## 乘积模型

用$1$表示正面，用$0$表示反面。一个结果是0和1组成的序列$\omega = (\omega_1, \omega_2, \ldots)$，所以样本空间是$\Omega_A = \{0, 1\}^{\mathbb{N}}$。第$n$次抛掷是坐标$\xi_n(\omega) = \omega_n$。对$a_1, \ldots, a_n \in \{0, 1\}$，集合
$$ C(a_1, \ldots, a_n) = \{ \omega \in \Omega_A : \omega_1 = a_1, \ldots, \omega_n = a_n \} $$ {#eq:pspace-cylinder}
是长度为$n$的*柱集*。它固定了前$n$次抛掷，其余抛掷任意。模型的σ-代数$\mathcal{F}_A$是由这些柱集生成的σ-代数，即可数多个$\{0, 1\}$的乘积σ-代数。公平硬币应使每个长度为$n$的柱集的概率为$2^{-n}$，因此我们要求在$\mathcal{F}_A$上有一个概率$\mathbb{P}_A$，使得
$$ \mathbb{P}_A \big( C(a_1, \ldots, a_n) \big) = 2^{-n} \quad \text{for all } n \text{ and all } a_1, \ldots, a_n . $$ {#eq:pspace-fair}
@fig:pspace-opening（a）画出了$\Omega_A$的树：每条分支是一个结果，分支上深度为$n$的节点是其前$n$次抛掷的柱集。如果某个柱集中间有若干次抛掷任意，它就是@eq:pspace-cylinder的有限并。@fig:pspace-cylinders展示了集合“第一次是正面、第三次是反面”，即$C(1, 0, 0) \cup C(1, 1, 0)$，其概率为$\frac14$。

::: figure fig:pspace-cylinders {fig=p3-pspace-cylinders width=0.9}
集合“第一次是正面、第三次是反面”在两个模型中的表示。上方，它是三次抛掷树中叶子$100$和$110$的并，每个叶子的概率为$\frac18$。下方，每个叶子$d_1 d_2 d_3$位于二进制数字以$d_1 d_2 d_3$开头的所有点所成区间之上，该集合为$[\frac12, \frac58) \cup [\frac34, \frac78)$，长度为$\frac14$。
:::

所有长度的柱集连同空集构成一个π系：两个柱集要么不相交，要么一个包含另一个。它们生成$\mathcal{F}_A$。因此π-λ定理表明，满足@eq:pspace-fair（@thm:pspace-law-unique）的概率至多有一个。它的存在性是可数多个概率乘积的定理（N6，第7.7节）。下一种模型为这个定理提供了一条捷径。

## 二进制数字的模型

设$\Omega_B = [0, 1)$，配备 Borel 集与勒贝格测度$\lambda$，并取@thm:uniform-interval-exists在 P1 中给出的均匀概率。每个$x \in [0, 1)$都有二进制展开$x = \sum_{n \ge 1} d_n(x) 2^{-n}$，其数字$d_n(x) \in \{0, 1\}$由公式$d_n(x) = \lfloor 2^n x \rfloor - 2 \lfloor 2^{n-1} x \rfloor$给出。该公式选取不以全 1 结尾的展开式。第$n$次抛掷即为数字$d_n$。

前$n$位数字为$a_1, \ldots, a_n$的事件是一个区间：
$$ \{ x : d_1(x) = a_1, \ldots, d_n(x) = a_n \} = \big[ k 2^{-n}, (k + 1) 2^{-n} \big), \qquad k = \sum_{i=1}^n a_i 2^{n-i} . $$ {#eq:pspace-dyadic}
它具有长度$2^{-n}$，这正是@eq:pspace-fair所要求的。这就是 N6 中二进制数字定理（@thm:fub-binary-digits）的内容：均匀点的各位数字相当于相互独立的公平抛掷。在@fig:pspace-cylinders中，树的每个叶节点都位于其对应区间之上。

## 程序的模型

第三个模型是一个程序。Go 的生成器`PCG`以固定种子产生一串 64 位字，每一位都是一次抛掷。`examples/P3/laws`包中的函数使用`Toss(rng, n)`进行$n$次抛掷。这个模型不是概率空间，因为该程序是从种子到比特的确定性映射。它之所以有用，是因为它的频率表现得像其他两个模型的概率，正如 P1 第 13 章的检验所展示的那样。

## 三个模型中有一个问题

::: example ex:pspace-first-head-even (第一个在偶数位置上的头)
设$E$为事件“第一次出现正面是在偶数位置”。在乘积模型中，第一次出现正面时，在第$k$位处对应圆柱$C(0, \ldots, 0, 1)$（其中有$k - 1$个零），其概率为$2^{-k}$。这些圆柱互不相交，而$E$就是它们在所有偶数$k$上的并集。因此$E \in \mathcal{F}_A$，并且
$$ \mathbb{P}_A(E) = \sum_{j \ge 1} 2^{-2j} = \frac{1/4}{1 - 1/4} = \frac13 . $$
在二进制数字模型中，当$2^{-k} \le x < 2^{-k+1}$时，$x$的第一个数字$1$位于第$k$位。因此，$E$是所有偶数$k$对应的区间$[2^{-k}, 2^{-k+1})$的并集，正如@fig:pspace-opening(b) 所示，总长度为$\frac14 + \frac1{16} + \cdots = \frac13$。点$x = 0$没有数字$1$，也不属于任何区间；在乘积模型中，全零序列也不属于该并集中的任何圆柱。这两个集合的概率都是$0$。

该包的检验`TestThreeModels`使用种子$1$运行$n = 100\,000$条长度为$64$的抛掷序列。其中，第一次出现正面位于偶数位置所占的比例为$0.33109$，而$\frac13 = 0.33333$。出现@fig:pspace-cylinders的情况所占的比例为$0.25128$，而$0.25$。在$\frac13$附近的频率，其标准误差为$\sqrt{(1/3)(2/3)/n} = 0.0015$，而该频率距$\frac13$有$1.5$个标准误差。
:::

@ex:pspace-first-head-even中的一致并非偶然。将点$x$映射到其数字序列$D(x) = (d_1(x), d_2(x), \ldots)$，则乘积模型的第$\xi_n$次抛掷，在$D(x)$处取值，就是数字$d_n(x)$。

::: proposition prop:pspace-three-models (数字把均匀分布律变成乘积分布律)
映射$D \colon [0, 1) \to \{0, 1\}^{\mathbb{N}}$从 Borel 集到$\mathcal{F}_A$是可测的。对$A \in \mathcal{F}_A$，公式$\mathbb{P}_A(A) = \lambda(D^{-1}(A))$在$\mathcal{F}_A$上定义了一个概率，且满足@eq:pspace-fair，并且它是唯一的。
:::

::: proof
由@eq:pspace-dyadic可知，$D^{-1}(C(a_1, \ldots, a_n))$是一个区间，因此是 Borel 集。圆柱集生成$\mathcal{F}_A$，所以由@prop:pspace-measurable-generator可知$D$可测。集合函数$A \mapsto \lambda(D^{-1}(A))$是一个概率：取原像保持补集和互不相交的并，并且$\lambda$是可数可加的。在长度为$n$的圆柱上，它给出@eq:pspace-dyadic的区间的长度$2^{-n}$，即@eq:pspace-fair。唯一性由@thm:pspace-law-unique给出，因为圆柱和$\emptyset$构成生成$\mathcal{F}_A$的 π-系统。
:::

所以乘积模型存在，而二进制数字的模型是通过映射$D$看到的乘积模型。在@sec:pspace-laws的语言中，数字序列是$\{0, 1\}^{\mathbb{N}}$中的一个随机元素，其分布为$\mathbb{P}_A$。

## 整个序列的事件

一个有限前缀可以决定一些事件，比如“第一次出现正面，第三次出现反面”。许多感兴趣的事件无法由任何前缀决定。设$S_n = \xi_1 + \cdots + \xi_n$为前$n$次抛掷中出现的正面次数。事件“正面出现频率趋于$\frac12$”是
$$ \Big\{ \frac{S_n}{n} \to \frac12 \Big\} = \bigcap_{k \ge 1} \bigcup_{N \ge 1} \bigcap_{n \ge N} \Big\{ \Big| \frac{S_n}{n} - \frac12 \Big| < \frac1k \Big\} . $$ {#eq:pspace-frequency-event}
从里向外读：对每个$k$，从某个$N$起，频率一直保持在$\frac12$的$\frac1k$范围以内。每个集合$\{ |S_n/n - \frac12| < \frac1k \}$依赖于前$n$次抛掷，因而是有限个圆柱的并。可数并和可数交都仍在$\mathcal{F}_A$中。因此该事件属于$\mathcal{F}_A$，有概率。Borel 在 1909 年证明这个概率是$1$[@borel1909]，P1 第 10.4 节用四阶矩证明了这一点。

该程序无法判断这一事件，因为任何长度前缀中的频率都无法确定极限值。它只能说明定理的内容，如@fig:pspace-opening(c)所示。本书的分工如下：定理存在于概率空间中，而程序则在前缀上检验这些定理。

::: pitfall pit:pspace-two-expansions (同一个数的两种展开)
像$\frac12$这样的二进有理数有两种二进制展开，即$0.1000\ldots$和$0.0111\ldots$。映射$D$采用前一种，因此以全 1 结尾的序列不是$D$的取值。这没有妨碍。这样的序列只有可数多个，每一个都是概率为$2^{-n} \to 0$的递减圆柱序列的交，因此它们组成的集合的$\mathbb{P}_A$概率为$0$。另一方面，如果不规定选哪一种展开，那么$d_n$就不是定义良好的函数。
:::

::: check chk:pspace-three-models
1. 求$[0, 1)$中二进制数字以$1, 0, 1$开头的点所成的区间及其长度。
2. 把事件“第二次抛掷是正面”写成长度$2$的圆柱的并，也写成二进制数字模型中区间的并。
3. 求第一次出现正面发生在$3$的倍数位置的概率。
:::
