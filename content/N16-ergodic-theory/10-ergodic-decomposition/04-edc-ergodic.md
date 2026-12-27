---
title: 遍历分解
---

现在考虑$\mathcal{Y} = \mathcal{I}$，即不变集的σ代数。点态遍历定理给出$\mathbb{E}[f \mid \mathcal{I}]$作为平均值的极限，这使得各个部分具有遍历性。

::: theorem thm:edc-ergodic-decomposition (遍历分解)
设$(X, \mathcal{B}, \mu, T)$为一个标准系统，无论是否可逆，设$\mu_x$为$\mathcal{I}$的条件测度。

1. 对几乎每一个$x$，映射$T$保持$\mu_x$，且$(X, \mathcal{B}, \mu_x, T)$是遍历的。
2. 对每个可积的$f$和几乎每一个$x$，平均值$A_N f(z)$收敛到$\int f \, d\mu_x$，对$\mu_x$-几乎每一个$z$都成立。
3. 对每个$A \in \mathcal{B}$
$$ \mu(A) = \int_X \mu_x(A) \, d\mu(x) . $$ {#eq:edc-decomposition}
:::

我们称@eq:edc-decomposition为$\mu$的**遍历分解**，测度$\mu_x$称为$\mu$的遍历部分。

::: proof
第3部分是$f = 1_A$时@thm:edc-disintegration的第2部分。我们可以假设$X$是紧度量空间$K$中的博雷尔子集。设$D$是$C(K)$中的可数稠密子集，它来自该定理的证明。

*各部分是不变的。* 设 $f \in D$。函数 $f \circ T$是有界且可测的，尽管它不一定连续。由 @lem:bkh-invariant的第3部分可知，对几乎每一个 $x$
$$ \int f \circ T \, d\mu_x = \mathbb{E}[f \circ T \mid \mathcal{I}](x) = \mathbb{E}[f \mid \mathcal{I}](x) = \int f \, d\mu_x . $$
同一个零测集对所有$f \in D$都够用。因此$T_* \mu_x$与$\mu_x$对每个$f \in D$给出相同的积分，从而对每个$f \in C(K)$也相同，即$T_* \mu_x = \mu_x$。

*第2部分.* 由@thm:bkh-birkhoff可知，使$A_N f(z)$不收敛到$\mathbb{E}[f \mid \mathcal{I}](z)$的$z$所成的集合$Z$测度为$0$。由@lem:edc-constant的第1部分可知，对几乎每一个$x$，$\mu_x(Z) = 0$成立。函数$\mathbb{E}[f \mid \mathcal{I}]$是$\mathcal{I}$-可测的。因此，由该引理的第2部分可知，它在$\mu_x$-几乎每一个$z$处的值等于它在$x$处的值，即$\int f \, d\mu_x$。

*各部分都是遍历的.* 取$x$，使得$T$保持$\mu_x$，且第2部分对所有$f \in D$成立。对这些$f$，平均值有界，所以由控制收敛定理，在$L^2(\mu_x)$中有$A_N f \to \int f \, d\mu_x$。由@thm:rmk-cc-dense可知，集合$D$在$L^2(\mu_x)$中稠密；又因为$T$保持$\mu_x$，$A_N$在该集合上是压缩映射。因此，对每个$f \in L^2(\mu_x)$，在$L^2(\mu_x)$中有$A_N f \to \int f \, d\mu_x$。令$A = T^{-1}A$。则$A_N 1_A = 1_A$，所以对$\mu_x$-几乎处处的点有$1_A = \mu_x(A)$，而$\mu_x(A)$等于$0$或$1$。
:::

若系统是遍历的，则对几乎每一个$x$有$\mu_x = \mu$。

::: example ex:edc-third ($\frac13$的旋转)
设圆上的$T x = x + \frac13$。集合$A$是不变的，当且仅当它与$x$一起包含$x + \frac13$和$x + \frac23$。因此，$\mathbb{E}[f \mid \mathcal{I}](x)$是$f$在这三个点上的平均值，并且
$$ \mu_x = \tfrac13 \big( \delta_x + \delta_{x + 1/3} + \delta_{x + 2/3} \big) . $$
在三个点$T$上构成一个循环，该循环是遍历的。每部分对应一个$x \in [0, \frac13)$。
:::

::: example ex:edc-markov (具有两个闭合类的马尔可夫移位)
设随机矩阵$P$具有两个块
$$ \begin{pmatrix} 0.9 & 0.1 \\ 0.5 & 0.5 \end{pmatrix} \ \text{for the states } 0, 1 , \qquad \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \ \text{for the states } 2, 3 , $$
其他位置为零。两个块的平稳分布分别是$(\frac56, \frac16)$和$(\frac12, \frac12)$。它们的平均$p = (\frac5{12}, \frac1{12}, \frac14, \frac14)$是$P$的平稳分布。集合$\{ x_0 \in \{0, 1\} \}$和$\{ x_0 \in \{2, 3\} \}$在差一个零测集的意义下不变，且每个的测度都是$\frac12$。在每个集合上，马尔可夫移位是遍历的（@thm:wmx-markov）。因此$\mu$有两个遍历部分，就是两个块的马尔可夫移位。符号$0$的概率为$\frac5{12}$。但在第一部分中，典型序列里零的比例是$\frac56$，第二部分中是$0$。
:::

::: pitfall pit:edc-mean (多次运行的平均值)
多次重复一个含有多个遍历部分的系统的运行，并对所有运行中的$f$取平均。结果接近$\int f \, d\mu$。一次长时间运行给出的是其起点所在部分的$\int f \, d\mu_x$。只有当几乎所有这些部分的积分都相等时，这两个数才对几乎每个起点都相等。
:::

::: check chk:edc-ergodic
1. 求$Tx = x + \frac25$在圆上的遍历部分。
2. 设$T$是关于勒贝格测度的$[0, 1)$上的恒等映射。$\mu_x$是什么？
3. 在马尔可夫移位的例子中，对函数$f$（当$x_0 = x_1$时为$1$，否则为$0$）计算$\lim A_N f(x)$。
:::
