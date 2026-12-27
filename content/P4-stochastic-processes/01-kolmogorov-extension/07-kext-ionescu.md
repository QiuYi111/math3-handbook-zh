---
title: 伊奥内斯库-图勒恰从柯尔莫哥洛夫
---

许多序列是逐步给出的，每一项都由前面的项定义。P3指出，这样的规则在序列上定义了一个法则（@thm:mkv-ionescu-tulcea），并对其可数状态空间进行了证明。在这里，我们利用扩展定理，对波兰空间的情形进行证明。

每一步的规则是一个从 $E^{n+1}$ 到 $E$（@def:cexp-kernel）的概率核 $P_n$：在已知过去 $x = (x_0, \ldots, x_n)$ 的条件下，下一个项服从分布 $P_n(x, \cdot)$。@fig:kext-ionescu 展示了前几步的树状结构。

::: figure fig:kext-ionescu {fig=p4-kext-ionescu width=1.0 panels=2}
波利亚 urn 模型从一个红球和一个黑球开始，红色球的核为$1$。（a）前三次抽取的树状图，每一步的概率基于过去的结果给出。（b）八个叶节点的概率：$\frac14$对应$111$和$000$，$\frac{1}{12}$对应其余六个叶节点。
:::

::: theorem thm:kext-ionescu-tulcea (Ionescu-Tulcea 定理对于波兰空间)
设$E$为一个波兰空间，$\mu$是定义在$E$上的分布律，对每个$n \ge 0$，$P_n$是从$E^{n+1}$到$E$的概率核。设$X_n$为$E^{\mathbb{N}}$的坐标，其中包含$\mathbb{N} = \{0, 1, 2, \ldots\}$和$\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$。

1. 存在唯一一个概率 $\mathbb{P}$ 在 $(E^{\mathbb{N}}, \mathcal{B}(E)^{\otimes \mathbb{N}})$ 上，使得对所有 $n$ 和所有贝尔集 $B_0, \ldots, B_n$，
$$ \mathbb{P}(X_0 \in B_0, \ldots, X_n \in B_n) = \int_{B_0} \mu(dx_0) \int_{B_1} P_0(x_0, dx_1) \cdots \int_{B_n} P_{n-1}(x_0, \ldots, x_{n-1}, dx_n) . $$ {#eq:kext-it-fdd}
2. 在$\mathbb{P}$下，$X_0$的定律是$\mu$，且$\mathbb{P}(X_{n+1} \in B \mid \mathcal{F}_n) = P_n(X_0, \ldots, X_n, B)$几乎必然成立，对每个$n$和每个博雷尔$B$。
3. 若$P_n(x_0, \ldots, x_n, \cdot) = P(x_n, \cdot)$为定义在$E$上的马尔可夫核$P$，则$\mathbb{P}$是典范链（@def:mkv-canonical）的分布$\mathbb{P}_\mu$，且$(X_n)$是以核$P$和初始分布$\mu$为特征的马尔可夫链。
:::

::: proof
第一步：前几项的法则。设 $\lambda_0 = \mu$ 在 $E$ 上。给定一个概率 $\lambda_n$ 在 $E^{n+1}$ 上，定义
$$ \lambda_{n+1}(C) = \int_{E^{n+1}} P_n(x, C_x) \, \lambda_n(dx) , \qquad C_x = \{ y \in E : (x, y) \in C \} , $$ {#eq:kext-it-step}
对于$C \in \mathcal{B}(E^{n+2})$。映射$x \mapsto P_n(x, C_x)$是可测的。确实，对于$C = A \times B$它具有$\mathbf{1}_A(x) P_n(x, B)$。使得该映射可测的集合$C$构成一个Dynkin系统，由每个$P_n(x, \cdot)$的可加性和连续性可知。因此，根据π-λ定理（@thm:salg-pi-lambda），它对每个$C$都是可测的。由单调收敛性可知$\lambda_{n+1}$是一个概率。通过简单函数和单调收敛性，对于$E^{n+2}$上的每一个可测函数$g \ge 0$，映射$x \mapsto \int_E g(x, y) \, P_n(x, dy)$是可测的，且满足$\int g \, d\lambda_{n+1} = \int_{E^{n+1}} \int_E g(x, y) \, P_n(x, dy) \, \lambda_n(dx)$。对于矩形@eq:kext-it-step，它给出@eq:kext-it-fdd右边的表达式，其中$n + 1$代替$n$。

*步骤2：一致性。* 由于$P_n(x, E) = 1$，我们得到$\lambda_{n+1}(C \times E) = \lambda_n(C)$。对于有限的$J \subseteq \mathbb{N}$和$n \ge \max J$，令$\nu_J$为$\lambda_n$在从$\{0, \ldots, n\}$到$J$的限制下的像。它不依赖于$n$，由最后一个恒等式可知，且族$(\nu_J)$由@eq:kext-proj-compose构成的投影性。由@thm:kext-extension可知，存在在$E^{\mathbb{N}}$上的概率$\mathbb{P}$，其像为$\nu_J$，且满足@eq:kext-it-fdd。覆盖$\{0, \ldots, n\}$的盒子构成一个π-系统，生成乘积σ-代数，因此$\mathbb{P}$由@thm:pspace-law-unique唯一确定。

*步骤3：条件分布。* 由构造可知，$(X_0, \ldots, X_n)$具有分布$\lambda_n$。每一个$A' \in \mathcal{F}_n$对于Borel集$A \subseteq E^{n+1}$都是$\{(X_0, \ldots, X_n) \in A\}$。由@eq:kext-it-step与$C = A \times B$，
$$ \mathbb{P}(A' \cap \{X_{n+1} \in B\}) = \int_A P_n(x, B) \, \lambda_n(dx) = \mathbb{E}\big[\mathbf{1}_{A'} \, P_n(X_0, \ldots, X_n, B)\big] . $$
这是第二部分。

*第4步：链式关系。* 由$P_n(x, \cdot) = P(x_n, \cdot)$可知，@eq:kext-it-fdd是@eq:mkv-fdd，而第2部分给出@eq:mkv-chain。
:::

::: lean thm:kext-ionescu-tulcea
:::

兰兰证明了该定理，无需对$E$[@ionescutulcea1949]施加任何条件，而是通过逐个坐标积分来代替紧集。P3给出了这一一般形式。波兰情形涵盖了第二章中的可数集、直线和$\mathbb{R}^d$。反之，对于$S = \mathbb{R}$和$T = \mathbb{N}$，该定理给出了扩张定理，因为每个$\lambda_{n+1}$可分解为$\lambda_n$与一个核$P_n$，依据@thm:cexp-regular-exists（@exr:kext-extension-from-it）。这种分解在每个波兰空间上成立，但P3并未证明这一点。

::: example ex:kext-polya-kernels (兰兰的核方法 urn 模型)
从罐中抽球，罐中有1个红球和1个黑球，每个球抽出后连同1个同色的球一起放回。用$1$表示红球，则第一次抽球的分布为$\mu = (\frac12, \frac12)$。抽取$x_0, \ldots, x_n$之后，罐中有$n + 3$个球，其中$1 + x_0 + \cdots + x_n$个是红球。所以
$$ P_n(x_0, \ldots, x_n, \{1\}) = \frac{1 + x_0 + \cdots + x_n}{n + 3} . $$
这个核使用了全部历史数据，而不仅是最新的抽样结果。通过@thm:kext-ionescu-tulcea，抽样形成一个随机序列。@fig:kext-ionescu的树为序列$110$赋予概率$\frac12 \cdot \frac23 \cdot \frac14 = \frac{1}{12}$，且$101$和$011$具有相同值。函数`PolyaSequenceProb`计算这些乘积。
:::

::: check chk:kext-ionescu
1. 用核$P_0(x, \cdot) = \mathcal{N}(x, 1)$和$\mu = \mathcal{N}(0, 1)$写出@eq:kext-it-fdd关于$n = 1$的表达式，并求出$(X_0, X_1)$的规律。
2. 在波利亚 urn 中，求 $\mathbb{P}(X_0 = 1, X_1 = 1, X_2 = 1, X_3 = 1)$。
3. 证明中何时使用了$E$是波兰的这一性质？
:::
