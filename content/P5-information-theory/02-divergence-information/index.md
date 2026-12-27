---
title: 相对熵、互信息与数据处理
---

每个公平比特被复制十次，每次复制前一份副本。每份副本以概率 $0.1$ 翻转该比特。最后一份副本还能说明最初比特的多少？@fig:mutu-processing 给出了每一步的答案。一份副本保留 $0.531$ 个比特，两份副本保留 $0.320$ 个比特，第十份副本保留 $0.008$ 个比特。

::: figure fig:mutu-processing {fig=p5-mutu-processing width=1.0}
关于第一个比特 $X_0$ 留在副本 $X_k$ 中的信息，其中 $k = 0, \ldots, 10$。每份副本以概率 $0.1$ 出错。条形是精确值。线条是本章的界 $0.64^k$。
:::

条形只能下降，因为任何副本对第一个比特的了解都不会比前一份副本更多。这就是数据处理不等式。在这个例子中，每一步还损失一个固定比例：至少损失所剩信息的 $36$%。

所有这些背后是同一个量，即两个分布律的分歧 $D(p \,\Vert\, q)$。它是当 $p$ 为真时，持有信念 $q$ 的代价。互信息是一对随机变量的分布律与两个独立随机变量的分布律之间的分歧。于是，关于分歧的不等式就成了关于信息、关于两个假设的检验，以及关于具有最大熵的分布律的不等式。

## 目标

学完本章后，你可以：

- 计算两个分布的散度以及两个变量之间的信息量，并说明这些数值对玩家和对测试意味着什么。
- 用链式法则展开散度和信息，并避免对三个变量的错误图像；
- 证明对数和不等式，并由此推导出凸性与数据处理性质；
- 限制一个比特及多个独立比特在噪声影响后剩余信息的量；
- 将散度转化为对所有事件的界限，使用皮茨克不等式；
- 求两个分布律之间最佳检验的指数，并对有限样本数给出显式界限；
- 求在给定均值条件下最大熵的分布规律，以及最接近给定分布的凸集中的分布规律。

## 先决条件

第一章：@def:entr-entropy、@lem:entr-gibbs、@thm:entr-bounds、@def:entr-conditional、@thm:entr-chain-rule、@thm:entr-conditioning。练习题还使用了@thm:entr-concave和@cor:entr-subadditivity。P1：@def:jd-joint-pmf、@def:conditional-pmf、@def:independent-random-variables、@thm:chebyshev-inequality、@thm:variance-of-sum、@def:total-variation、@prop:markov-tv-formula和@def:stationary-distribution，用于两个练习题。N1：@thm:taylor-lagrange、@thm:intermediate-value、@prop:derivative-sign-monotone、@prop:convex-second-derivative和@prop:jensen-finite，用于一个练习题。N3：@thm:cpt-heine-borel、@thm:mcont-extreme-value。

如同第一章所述，所有集合$\mathcal{X}, \mathcal{Y}, \mathcal{Z}, \mathcal{U}$都是有限且非空的，关于$\mathcal{X}$的法则是一个函数$p \ge 0$，满足$\sum_x p(x) = 1$，而$\log$是以$2$为底的对数。我们用$\ln$表示自然对数。$p$的支持集是所有满足$p(x) > 0$的$x$的集合。$(X, Y)$的联合分布是$P_{XY}$，$P_X$和$P_Y$是它的边缘分布。单词$(x_1, \ldots, x_n)$是$x^n$，而$p^n$是$n$个独立抽取的$p$的分布。

从 $\mathcal{X}$ 到 $\mathcal{Y}$ 的信道 $W$ 对每个输入 $x$ 给出在 $\mathcal{Y}$ 上的一个分布 $W_x$，满足 $W_x(y) = W(y \mid x)$。如果输入服从分布 $p$，则输出服从分布 $pW$，其中 $(pW)(y) = \sum_x p(x) W_x(y)$。噪声为 $p$ 的二元对称信道以概率 $p$ 翻转一个比特。对于两个概率 $a$ 和 $b$，我们记作 $a * b = a(1 - b) + b(1 - a)$。这是两个独立事件中恰好有一个发生的概率。

程序位于`examples/P5/divergence/`。
