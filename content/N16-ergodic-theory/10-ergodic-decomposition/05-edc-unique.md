---
title: 只有一种方法
---

同样的$\mu$能否以另一种方式作为遍历测度的平均？若要对无穷多个测度提出这个问题，我们需要在测度的集合上定义一个测度。

设$\mathcal{M}(X)$为定义在$\mathcal{B}$上的概率测度集合，其最小的σ-代数使得所有映射$\nu \mapsto \nu(A)$满足$A \in \mathcal{B}$均为可测函数。则对每个有界可测函数$f$，$\nu \mapsto \int f \, d\nu$都是可测的。设$\mathcal{E}(X, T)$为保持$\nu \in \mathcal{M}(X)$且满足$T$的那些$T$所构成的集合。对于定义在$\mathcal{M}(X)$上的概率测度$P$，$P$的*均值*是测度$\mu(A) = \int \nu(A) \, dP(\nu)$。同样地，对每个有界可测函数$f$，也有$\int f \, d\mu = \int \big( \int f \, d\nu \big) dP(\nu)$。

::: proposition prop:edc-unique (分解是唯一的)
设$X$为标准空间，$T : X \to X$为可测的。

1. 集合$\mathcal{E}(X, T)$在$\mathcal{M}(X)$中是可测的。
2. 设$T$保持$\mu$，并设$\mu_x$为$\mathcal{I}$的条件测度。在映射$x \mapsto \mu_x$下，$\mu$的像是$\mathcal{M}(X)$上的概率测度$P$，满足$P(\mathcal{E}(X, T)) = 1$，且平均为$\mu$。
3. 这个$P$是唯一具有这两个性质的。
:::

::: proof
设$D \subseteq C(K)$如前所述是可数且稠密的。

*第1部分.* 测度$\nu$是不变的，当且仅当对所有$f \in D$都有$\int f \circ T \, d\nu = \int f \, d\nu$。这些是可数个可测条件。对不变的$\nu$，@thm:edc-ergodic-decomposition的证明结尾表明：如果在$L^2(\nu)$中对所有$f \in D$都有$A_N f \to \int f \, d\nu$，那么$\nu$是遍历的。反过来是@thm:bkh-von-neumann。因此，对不变的$\nu$，遍历性意味着当$N \to \infty$时，对所有$f \in D$都有$\int \lvert A_N f \rvert^2 \, d\nu - ( \int f \, d\nu )^2 \to 0$。每一项都是$\nu$的可测函数，所以$\mathcal{E}(X, T)$是可测的。

*第2部分.* 映射$x \mapsto \mu_x$是可测的，因为每个$x \mapsto \mu_x(A)$都是可测的。其余部分由@thm:edc-ergodic-decomposition得出。

*第三部分.* 设$Q$具有两个性质。设$G$是所有$x$组成的集合，且对任意$f \in D$都有$A_N f(x) \to \int f \, d\mu_x$。则$\mu(G) = 1$由@thm:bkh-birkhoff得出。由于$\mu$是$Q$的平均值，我们有$\nu(G) = 1$几乎处处成立于$Q$-几乎每一个$\nu$。取一个同时满足该性质的$\nu$，且为遍历的。对于$\nu$-几乎每一个$x$，当$A_N f(x)$在$f \in D$下取平均时，收敛于$\int f \, d\nu$，由@thm:bkh-birkhoff对$\nu$得出，且收敛于$\int f \, d\mu_x$。因此，$\mu_x = \nu$几乎处处成立于$\nu$-几乎每一个$x$。对定义在$\mathcal{M}(X)$上的每一有界可测函数$F$，这都成立。
$$ \int F(\mu_x) \, d\mu(x) = \int \Big( \int F(\mu_x) \, d\nu(x) \Big) dQ(\nu) = \int F(\nu) \, dQ(\nu) . $$ {#eq:edc-law}
左边是$\int F \, dP$。所以$Q = P$。
:::

@fig:edc-simplex展示了三个遍历测度的情形。

::: figure fig:edc-simplex {fig=n16-edc-simplex width=0.95 panels=2}
左：一个有$\nu_1, \nu_2, \nu_3$三个遍历测度的系统。只有当权重按唯一一种方式选取时，测度$\mu$才是这三个测度的质心。右：正方形中也可以用两组顶点表示它的中心。因此正方形不是某个映射的不变测度的集合。
:::

对于紧度量空间上的连续映射，由@thm:uqe-extreme可知，遍历测度是$M(X, T)$中的极值点。Choquet定理指出，在可度量的紧凸集内，每个点都是极值点上概率测度的平均值[@phelps2001, 第3章]。对于不变测度，该测度是唯一的。

::: example ex:edc-coins (两种硬币的混合物)
随机选取两个硬币中的一个（每个硬币被选中的概率均为$\frac12$）：一个硬币出现正面的概率为$0.3$，另一个硬币出现正面的概率为$0.6$。然后一直抛掷这个硬币。测度$\mu$定义在$\{0, 1\}^{\mathbb{N}}$上，其表达式为$\frac12 (\nu_{0.3} + \nu_{0.6})$，其中$\nu_p$是参数为$\nu_p(x_0 = 1) = p$的伯努利测度。平移保持$\mu$不变，且每个$\nu_p$都是遍历的（@prop:mps-bernoulli-ergodic），因此$\nu_{0.3}$和$\nu_{0.6}$是其遍历分量。第一次抛掷出现正面的概率为$0.45$。前两次都出现正面的概率为$\frac12 (0.09 + 0.36) = 0.225$，且该概率大于$0.45^2 = 0.2025$。因此，各次抛掷并不独立。在@fig:edc-coins中，正面出现的比例能说明所选的是哪个硬币。
:::

::: figure fig:edc-coins {fig=n16-edc-coins width=0.85}
@ex:edc-coins混合的 200 个序列，横轴为经过$n$次抛掷后的正面比例。这些曲线趋近于$0.3$和$0.6$，没有一条趋近于均值$0.45$。
:::

设$\mu$是定义在$\{0, 1\}^{\mathbb{N}}$上的测度，它在有限位置置换下保持不变。根据德·菲尼蒂定理（@prop:mconv-de-finetti），它是$\nu_\theta$的混合平均，其中$0 \le \theta \le 1$。所有$\nu_\theta$对于平移都是遍历的，因此根据@prop:edc-unique，它们是$\mu$的遍历分量。

熵也满足这种分解的可加性。两部分的情形见@exr:kse-affine。

::: proposition prop:edc-entropy (熵等于各部分的熵的加权平均)
对于遍历分量为$\mu_x$的标准系统，有$h_\mu(T) = \int h_{\mu_x}(T) \, d\mu(x)$。
:::

证明见@exr:edc-entropy。

::: check chk:edc-unique
1. 按@ex:edc-coins中定义，设$\mu = \frac12(\nu_{0.3} + \nu_{0.6})$。求@prop:edc-unique的$P$，并求$\mu$以比特为单位的熵。
2. 两个遍历测度$\nu \ne \nu'$满足$\frac12(\nu + \nu') = \frac12(\rho + \rho')$，其中$\rho$和$\rho'$都是遍历的。由此能推出什么？
3. 两个硬币的混合是否是某个$p$的伯努利测度？
:::
