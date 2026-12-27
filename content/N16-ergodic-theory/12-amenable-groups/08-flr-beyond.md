---
title: 超出一个映射
---

现在我们看到一个混合作用$\mathbb{Z}^2$，尽管三个彼此远离的集合仍可能保持相关。Rokhlin在1949年问过：这对单个映射也可能发生吗？到2006年这个问题仍未解决[@delarue2006b]。

## Ledrappier作用

为$\mathbb{Z}^2$的每个点染上$0$或$1$，使每个小三角形中的和都是偶数：$X$是那些$x \in \{0, 1\}^{\mathbb{Z}^2}$的集合，其中$x_{i,j} + x_{i+1,j} + x_{i,j+1}$对所有$i, j$都是偶数（@fig:flr-ledrappier）。三角形中的两个比特决定第三个。第$j + 1$行由第$j$行推出，所以$x_{i,0}$中$i \in \mathbb{Z}$的比特决定上面所有各行。若已知第$j + 1$行，则一个比特$x_{0,j}$就确定整行$j$，向右和向左都能确定。所以$x_{0,j}$中$j < 0$的比特决定下面所有各行。这些比特$x_{i,0}$和$x_{0,j}$是*自由的*比特：它们的每一种选择都恰好对应$X$中的一个点。设$\mu$为$X$上的概率，其中自由比特相互独立且公平。平移$(T_ux)_v = x_{u+v}$把$X$映到自身。

现在把比特的和用代数表示。设$\mathbb{F}_2$是元素为$0$和$1$的域，设$\mathbb{F}_2(a)$是单变量$a$的有理函数域。我们给位置$u = (i, j)$赋值$p_u = a^i(1 + a)^j$。对有限集$S \subset \mathbb{Z}^2$，设$p_S \in \mathbb{F}_2(a)$为$p_u$在$u \in S$上的和，设$\varphi_S(x)$为$x_u$在$u \in S$上对$2$取模的和。原点处小三角形的和为$1 + a + (1 + a) = 0$。

::: lemma lem:flr-ledrappier-sums (比特之和)
若$p_S = 0$，则$\varphi_S = 0$在$X$上成立。若$p_S \ne 0$，则$\varphi_S$以概率$\frac12$各取$0$和$1$。
:::

::: proof
每个比特$x_u$都是有限多个自由比特对$2$取模的和。我们反复使用规则$x_{i,j} + x_{i+1,j} + x_{i,j+1} = 0$来求它。这些值也满足同样的规则$p_{i,j} + p_{i+1,j} + p_{i,j+1} = 0$。所以存在有限个自由位置组成的集合$W$，使得$\varphi_S = \varphi_W$在$X$上成立，且$p_S = p_W$。

自由位置的值为：对$i \in \mathbb{Z}$是$a^i$，对$j < 0$是$(1 + a)^j$。一个或多个（有限个）不同项的和不是$0$。若出现$(1 + a)^j$的幂且$j < 0$，则这个和在$a = 1$处有极点。否则，它就是$a$的不同次幂之和。所以$p_W = 0$当且仅当$W$为空。此时$\varphi_W = 0$。若$W$不为空，则$\varphi_W$是独立公平比特对$2$取模的和，所以它是一个公平比特。
:::

::: proposition prop:flr-ledrappier (兰兰)
平移$T_u$在$X$上给出$\mathbb{Z}^2$的作用，保持$\mu$，并且是混合的。对$A = \{ x \in X : x_{0,0} = 0 \}$和所有$n \ge 0$
$$ \mu \big( A \cap T_{(2^n, 0)}^{-1}A \cap T_{(0, 2^n)}^{-1}A \big) = \frac14 , \qquad \text{but} \qquad \mu(A)^3 = \frac18 . $$ {#eq:flr-quarter}
所以这个作用不具有*$3$阶混合*：这要求当$u$、$v$、$u - v$都离开每个有限集时，对一切集合，$A \cap T_u^{-1}B \cap T_v^{-1}C$的测度都趋于$\mu(A)\mu(B)\mu(C)$。
:::

::: proof
*多个位置上的比特。* 设$u_1, \dots, u_m$是位置，使得每个非空子集$S$都满足$p_S \ne 0$。我们断言比特$x_{u_1}, \dots, x_{u_m}$相互独立且公平。设$e \in \{0, 1\}^m$。$x_{u_k} = e_k$的指示函数是$\frac12(1 + (-1)^{x_{u_k} + e_k})$。把这些$m$个函数相乘并积分。由引理，所有非空子集对应的项都给出$0$，只剩下$2^{-m}$。这就是要证的结论。

*移位操作保持 $\mu$。* 设 $w_1, \dots, w_m$ 为自由位置，且 $u = (i, j)$。对于非空集合 $S$ 中的这些位置，集合 $S + u$ 的值为 $a^i(1 + a)^jp_S \ne 0$。因此，在 $T_ux$ 的自由位置上的比特，即在 $x$ 的 $w_k + u$ 处的比特，仍然是相互独立且公平的。自由比特决定了该点，所以 $T_ux$ 的规律是 $\mu$。

*混合。* 设 $\chi_S = (-1)^{\varphi_S}$。由引理 $\int \chi_S \, d\mu$ 可得 $1$ 对于 $p_S = 0$，且 $0$ 对于 $p_S \ne 0$。取有限集 $S$ 和 $S'$ 以及 $u = (i, j)$。函数 $\chi_S \cdot \chi_{S'} \circ T_u$ 是 $(-1)^{\varphi_S + \varphi_{S' + u}}$，因此当 $p_S = a^i(1 + a)^j p_{S'}$ 时其积分是 $1$，否则是 $0$。若 $p_S$ 或 $p_{S'}$ 是 $0$，则对所有 $u$ 积分均为 $\int \chi_S \, d\mu \int \chi_{S'} \, d\mu$。若两者均不是 $0$，则该方程至多有一个解 $(i, j)$，因为 $a^i(1 + a)^j = 1$ 仅在 $i = j = 0$ 时成立。因此，对所有 $u$ 中除一个外的值，积分是 $0 = \int \chi_S \, d\mu \int \chi_{S'} \, d\mu$。依赖于有限多个比特的集合的指示函数是函数 $\chi_S$ 的线性组合。由 @lem:wmx-pi-dense 可得 @eq:flr-mixing 对所有集合成立，如同在 @prop:flr-bernoulli 的证明中所示。

*三个集合。* 在$\mathbb{F}_2(a)$中，有$(1 + a)^2 = 1 + a^2$，因此有$(1 + a)^{2^n} = 1 + a^{2^n}$。所以位置$(0, 0)$、$(2^n, 0)$和$(0, 2^n)$的值分别是$1$、$a^{2^n}$和$1 + a^{2^n}$，它们的和为$0$。由引理
$$ x_{0,0} + x_{2^n,0} + x_{0,2^n} \text{ is even for all } x \in X . $$ {#eq:flr-big-triangle}
在@eq:flr-quarter中，集合由$x_{0,0} = 0$和$x_{2^n,0} = 0$给出。这两个比特相互独立且公平，因为$1$、$a^{2^n}$和$1 + a^{2^n}$都不是$0$。测度为$\frac14$。
:::

::: figure fig:flr-ledrappier {fig=n16-flr-ledrappier width=0.7}
莱德拉皮耶（Ledrappier）系统中一个点上的边长为$64$的正方形。比特$1$为深色。边长为$16$的三角形的三个顶点处的比特之和为偶数；同样，每个这种形式、边长为$2^n$的三角形，在任意位置上的顶点比特之和也为偶数。
:::

莱德拉皮耶（Ledrappier）于1978年发现了这一作用［@ledrappier1978］。一个$n \times n$的、$x$阶方阵，由其$n^2$个比特中的$2n - 1$个确定（@exr:flr-ledrappier-patterns）。所以它每个点几乎不携带信息。

## 四个未证明的定理

本卷中的任何证明都不使用这些结果。第一个结果可由交换映射的回复性推出（@exr:fmr-commuting）。

::: theorem thm:flr-szemeredi-zd (福斯滕伯格与卡茨内尔森，如下所述)
设$E \subseteq \mathbb{Z}^d$，并假设对某个$\delta > 0$，存在边长$N$可任意大的立方体$c + [0, N)^d$，它们至少包含$\delta N^d$个$E$中的点。那么对每个有限的$V \subset \mathbb{Z}^d$，都存在$c \in \mathbb{Z}^d$和$n \ge 1$，使得对所有$v \in V$都有$c + nv \in E$［@furstenbergkatznelson1978］。
:::

设$\xi$是$X$的有限划分，$F \subseteq \Gamma$有限。令$\xi^F$为划分$T_g^{-1}\xi$的并（$g \in F$）。当$\Gamma = \mathbb{Z}$、$F = [0, n)$时，这就是第8章中的$\xi_0^{n-1}$。

::: theorem thm:flr-entropy (奥恩斯坦与韦斯，如下所述)
设$\Gamma$是一个无限可数的顺从群。

1. 对每个保持概率测度的作用，以及每个有限划分$\xi$，对每个 Følner 序列，极限$h(\xi) = \lim_n \frac{1}{\lvert F_n \rvert} H(\xi^{F_n})$都存在。该极限与序列无关［@ornsteinweiss1987］。
2. 取两个熵相同的有限分布$p$和$q$，即$H(p) = H(q)$。在$\Gamma$上用分布$p$和$q$独立染色的两个平移是同构的［@ornsteinweiss1987］。
:::

对于这样的$\Gamma$，因子系统的熵不会超过系统本身的熵，正如单个映射的情形（@prop:kse-invariant）。对于自由群，用两种均匀颜色染色的平移，以用四种均匀颜色染色的平移为因子［@ornsteinweiss1987］。

鲍文为更大的一类群定义了熵。一个可数群是*sofic*的，如果对每个有限的$K \subseteq \Gamma$和$\varepsilon > 0$，都存在一个有限的非空集合$D$以及$D$的置换$\sigma_g$（$g \in \Gamma$），满足如下条件：至少有$(1 - \varepsilon)\lvert D \rvert$个点$v \in D$，对所有$g, h \in K$满足$\sigma_g\sigma_hv = \sigma_{gh}v$，对所有$g \ne h$∈$K$满足$\sigma_gv \ne \sigma_hv$。顺从群和自由群都是 sofic 的。

::: theorem thm:flr-sofic (鲍文指出)
设$\Gamma$是一个可数 sofic 群，$p$和$q$是两个有限分布。若在$\Gamma$上用分布$p$和$q$独立染色的两个平移同构，则$H(p) = H(q)$［@bowenl2010，定理 1.1］。
:::

对于自由群，具有两种和四种公平颜色的移位并不同构。

最后一个定理仅保留轨道。

::: theorem thm:flr-orbits (戴伊、奥恩斯坦与韦斯，如下所述)
设$\Gamma$和$\Lambda$是无限可数的顺从群。每个群都在一个无原子的标准空间上遍历地作用，并保持其概率测度。再假设满足$g \ne 1$的$T_g$几乎不固定任何点。那么这两个测度空间之间存在一个在零测集意义下的同构，它把$\Gamma$的几乎每个轨道映到$\Lambda$的某个轨道上［@dye1959；@ornsteinweiss1980］。
:::

所以，无理旋转的轨道与伯努利平移的轨道看起来一样。

::: check chk:flr-beyond
1. 由第$j = 0$行计算$X$中一个点的第$j = 1$行和第$j = 2$行。哪三个比特显示了@eq:flr-big-triangle的$n = 1$的情形？
2. 如果把$2^n$换成$3$，@eq:flr-quarter中集合的测度还是$\frac14$吗？
:::
