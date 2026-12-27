---
title: 随机序列的应用
---

@cor:kext-existence和@thm:kext-ionescu-tulcea构成本卷的主要随机序列。对$\mathbb{R}^{\mathbb{N}}$上的每一种乘积律，Kolmogorov 0-1律（@thm:indep-kolmogorov-01）都成立。当所有因子都相同时，Hewitt-Savage定律（@thm:indep-hewitt-savage）也成立。协方差$e^{-\lvert s - t \rvert}$给出平稳的Ornstein-Uhlenbeck过程，第九章将研究它。第二章从@thm:kext-ionescu-tulcea的链开始。这里我们再看一种序列。

## 可交换序列

取值于波兰空间$S$的序列$(X_n)_{n \ge 1}$称为可交换的，是指对每个$n$和$\{1, \ldots, n\}$的每个置换$\sigma$，$(X_{\sigma(1)}, \ldots, X_{\sigma(n)})$与$(X_1, \ldots, X_n)$具有相同的分布。独立同分布的序列是可交换的。它们的混合也是可交换的：随机抽取一个分布$\lambda$，然后生成独立同分布、分布为$\lambda$的各项。

@ex:kext-polya-kernels中的波利亚罐模型就是这样一个混合。这里$X_n$是第$n$次抽到的结果，所以第一次抽取是$X_1$。这个例子从时间$0$开始，把它记为$X_0$。它的抽取是可交换的，因为$n$次抽取中含$k$个红球的序列，无论顺序如何，概率都是$k! \, (n - k)! / (n + 1)!$。根据@eq:mconv-beta-binomial，红球比例趋于一个均匀分布的极限$\Theta$。在给定$\Theta = \theta$的条件下，这些抽取相互独立，相当于出现红球的概率为$\theta$的硬币投掷（@eq:mconv-mixture）。@fig:kext-exchangeable展示了十次运行的红球比例及其极限的分布。

::: figure fig:kext-exchangeable {fig=p4-kext-exchangeable width=1.0 panels=2}
从红球、黑球各一个开始，用 numpy 随机种子$5$模拟波利亚罐模型。（a）$2000$次抽取中红球的比例，共十次运行，各自收敛到自己的随机极限。（b）$5000$次运行在第$2000$次抽取后红球比例的直方图，叠加均匀密度。
:::

Go 函数`PolyaFraction`运行这个罐模型，`KSUniform`计算经验分布函数$F_n$到均匀分布的柯尔莫哥洛夫距离$\sup_x \lvert F_n(x) - x \rvert$。以种子$1$进行$10^4$次运行、每次抽取$10^5$次时，前五个红球比例分别为$0.1253$、$0.5438$、$0.0893$、$0.6746$和$0.4954$。这$10^4$个红球比例到均匀分布的柯尔莫哥洛夫距离为$0.0057$。

德菲尼蒂定理指出，每个可交换序列都是这样的混合。P3 对取值为$\{0, 1\}$的情形（@prop:mconv-de-finetti）给出了证明梗概。下面是波兰空间情形下的版本。对每个$\omega$，令$\Lambda_\omega$为$S$上的一个分布，并把$\Lambda(B)$记作随机变量$\omega \mapsto \Lambda_\omega(B)$。

::: proposition prop:kext-de-finetti (德菲尼蒂定理) {lean="none: Mathlib has no exchangeable sequences and no de Finetti theorem"}
设$(X_n)_{n \ge 1}$是取值于波兰空间$S$的可交换序列，$\mathcal{E}_X$为其可交换σ-代数，定义见@def:indep-exchangeable。则存在一族$S$上的分布$(\Lambda_\omega)$，使得对每个博雷尔集$B$，$\Lambda(B)$都是$\mathcal{E}_X$-可测的，并且对每个$n$和所有博雷尔集$B_1, \ldots, B_n$，下式成立：
$$ \mathbb{P}(X_1 \in B_1, \ldots, X_n \in B_n \mid \mathcal{E}_X) = \Lambda(B_1) \cdots \Lambda(B_n) \quad \text{almost surely.} $$ {#eq:kext-de-finetti}
对几乎每一个$\omega$，$\Lambda_\omega$是经验律$\frac1n \sum_{k \le n} \delta_{X_k(\omega)}$的弱极限。
:::

我们不证明这个定理。证明用到P3第11章中的倒向鞅，思路与@prop:mconv-de-finetti[@durrett2019，第4章]中的梗概相同。由@eq:kext-de-finetti可知，对几乎每个$\omega$，给定$\mathcal{E}_X$时该序列的条件分布具有@cor:kext-existence的乘积分布$\Lambda_\omega^{\otimes \mathbb{N}}$的有限维分布；由@prop:kext-fdd-determine可知，有限维分布决定了这个条件分布的分布。对于分布为$\nu$的独立序列，Hewitt-Savage定理使得$\mathcal{E}_X$是平凡的，于是对几乎每个$\omega$，$\Lambda_\omega = \nu$成立。对波利亚罐模型，对几乎每个$\omega$，$\Lambda_\omega$就是红球概率为$\Theta(\omega)$的硬币。

::: check chk:kext-uses
1. 求 Pólya 罐模型中的$\mathbb{P}(X_1 = 1, X_2 = 1)$，并证明前两次抽取不相互独立。
2. 设$\lambda_1$和$\lambda_2$为定义在$S$上的分布律。以概率$\frac12$独立地抽取$\lambda_1$或$\lambda_2$，并依此分布生成独立的随机变量。证明该序列是可交换的。
3. 在第2部分中两种不同分布的序列里，$\mathcal{E}_X$中的哪个事件能把$\lambda_1$和$\lambda_2$区分开？
:::
