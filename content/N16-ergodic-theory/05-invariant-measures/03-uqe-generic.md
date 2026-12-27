---
title: 通用点与周期轨道
---

测度$\frac1N \sum_{n < N} \delta_{T^n x}$将质量$\frac1N$赋予轨道$x$的前$N$个点，且重复计数。它对$f$的积分是$A_N f(x)$。

::: definition def:uqe-generic (通用点)
设$X$为紧致度量空间，$T : X \to X$连续，$\mu$是$X$上的Borel概率测度。如果对每个$f \in C(X)$都有$A_N f(x) \to \int f \, d\mu$，那么点$x$称为测度$\mu$的**典型点**。
:::

一个点至多对一个测度是通用的。该测度是不变的，因为$A_N (f \circ T)(x) - A_N f(x) = \frac1N (f(T^N x) - f(x)) \to 0$。

边界$\partial B$由这样的点组成：它们既在$B$的闭包中，也在其补集的闭包中。

::: lemma lem:uqe-boundary (边界小的集合)
设$x$是$\mu$的典型点，并设$B$是满足$\mu(\partial B) = 0$的Borel集。则$A_N 1_B(x) \to \mu(B)$。
:::

::: proof
若$B$为空，则无需证明。若不然，设$g_j(y) = \max(1 - j \, d(y, \overline{B}), 0)$。这些连续函数递减至$1_{\overline{B}}$。因此，$A_N 1_B(x)$的上极限对每个$j$至多为$\int g_j \, d\mu$，且此值趋近于$\mu(\overline{B}) = \mu(B)$。对$B$的补集同样成立的上界给出了下极限。
:::

::: theorem thm:uqe-generic (几乎所有点都是典型的)
设$X$为紧致度量空间，$T : X \to X$为连续函数。若$\mu \in M(X, T)$是遍历的，则关于$\mu$几乎每个$x$都是$\mu$的典型点。
:::

::: proof
对于一个函数 $f$，我们在一个零测集 $E_f$ 外满足 $A_N f \to \int f \, d\mu$，由 @thm:bkh-birkhoff 得出。存在不可数多个函数，因此我们使用其中的可数个函数。由 @cor:sw-separable 知存在一个可数稠密集 $D \subseteq C(X)$。集合 $E = \bigcup_{f \in D} E_f$ 是一个零测集。

令$x \notin E$、$f \in C(X)$和$\varepsilon > 0$。选取$g \in D$，满足$\lVert f - g \rVert_\infty < \varepsilon$。则$A_N f(x)$与$A_N g(x)$之差的绝对值小于$\varepsilon$，$f$与$g$的积分之差亦然。故对每个$\varepsilon$，$\lvert A_N f(x) - \int f \, d\mu \rvert$的上极限至多为$2\varepsilon$。
:::

::: example ex:uqe-doubling (一个映射的通用点)
设$T$为二倍映射。点$0$对$\delta_0$是典型的，点$\frac13$对$\frac12(\delta_{1/3} + \delta_{2/3})$是典型的。一个数对$m$是典型的，当且仅当它在底数$2$下是正规的。每一个连续函数都是在二进制区间上的阶梯函数的等度极限，另一方向是@lem:uqe-boundary。

把$x$写成$2$进制小数，各位数字相互独立，并满足概率为$\frac14$的$1$。$x$的分布是另一个遍历测度（@exr:uqe-uncountable）。@fig:uqe-generic的右半部分展示了具有这种数字的一条轨道的开头。
:::

::: figure fig:uqe-generic {fig=n16-uqe-generic width=0.95}
两个二倍映射轨道各自的前$10^5$个点，按$32$个区间分组统计。起点的二进制数字是随机的。左图：数字$1$的概率为$\frac12$。右图：其概率为$\frac14$。黑线表示概率分布：左图高度为$1$；右图为$32 \cdot (\frac14)^j (\frac34)^{5 - j}$，对应长度为$5$、含$j$个1的数字串。
:::

@thm:uqe-generic需要一个遍历的$\mu$：对于$\mu = \frac12(\delta_0 + \delta_1)$以及$\{0, 1\}$的恒等关系，没有任何点是典型的。一个映射也可能存在对任何测度都不典型的点（@exr:uqe-no-limit）。

## 全移位中的周期轨道

若$T^q p = p$，则$p$是$\frac1q \sum_{n<q} \delta_{T^n p}$的典型测度。无理旋转没有这样的测度。对于全移位，它们接近不变测度。关于$\Sigma_k^{\pm}$的拓扑，请参见@prop:symb-two-sided。字$w = w_0 \dots w_{l-1}$的圆柱集$[w]$是满足$x_i = w_i$的序列$x$的集合，其中$0 \le i < l$成立。

::: theorem thm:uqe-periodic-dense (周期轨道在这些测度中稠密。)
设$X$为单边空间$\Sigma_k$或双边空间$\Sigma_k^{\pm}$，带有移位$\sigma$。对每个$\mu \in M(X, \sigma)$，无论它是否遍历，都存在一列周期点，其测度弱收敛于$\mu$。
:::

::: proof
我们断言：对每个$L$和$\varepsilon > 0$，都存在一个周期点$p$，其测度$\mu_p$对每个长度不超过$\le L$的字$w$都满足$\lvert \mu_p([w]) - \mu([w]) \rvert < \varepsilon$。这就足够了：取$L \to \infty$和$\varepsilon \to 0$。这两个测度都不变，因此其他位置上的柱集与$0, \dots, l - 1$处的柱集测度相同。有限个坐标的函数是若干柱集示性函数的组合，所以其积分收敛。这些函数在$C(X)$中稠密，因为$X$上的连续函数是一致连续的。

长词中的计数。设$n \ge L$，词$w$的长度为$l \le L$。对长度为$n$的词$u$，令$\lvert u \rvert_w$是$w$在$u$中出现的次数。对每个$j \le n - l$，测度$\mu([w]) = \mu(\sigma^{-j}[w])$等于对所有满足如下条件的长度$n$的词$u$求和$\mu([u])$：$w$出现在位置$j$处。对$j$求和，得到$(n - l + 1) \, \mu([w]) = \sum_{u} \mu([u]) \, \lvert u \rvert_w$。

粘合。选取整数$c \ge 1$和$c_u \ge 0$，使得$\sum_u c_u = c$且$\sum_u \lvert \frac{c_u}{c} - \mu([u]) \rvert < \frac1n$。把每个词$u$连续写$c_u$次，令$p$为这个长度$cn$的块所形成的周期序列。$w$在一个周期中的出现，要么在某个$u$的副本内部，要么出现在两个副本相接的$c$个位置处；每个相接位置至多有$l - 1$次出现。因此$\mu_p([w])$与$\frac{1}{cn} \sum_u c_u \lvert u \rvert_w$相差至多$\frac{l - 1}{n}$。由于$\lvert u \rvert_w \le n$，这个和与$\frac1n \sum_u \mu([u]) \lvert u \rvert_w$相差小于$\frac1n$。由上面的计数，最后一个数不超过$\mu([w])$加$\frac{l - 1}{n}$。总误差小于$\frac{2L}{n}$，我们取$n \ge \frac{2L}{\varepsilon}$。
:::

一个周期测度是遍历的。因此在全移位中，$M(X, \sigma)$的角点在其内部是稠密的，不像@fig:uqe-simplex中的情况。

::: check chk:uqe-generic
1. 设$x \in \Sigma_2$在位置$1, 2, 4, 8, \dots$处取符号$0$，其余位置取$1$。对于哪种测度而言，$x$是典型的？其轨道在非$111\ldots$的序列构成的开集$U$中所花费的时间占比是多少？为何这不与@lem:uqe-boundary矛盾？
2. @thm:uqe-generic的证明在哪里用到了$X$是紧集这一条件？
3. 设$\mu = \frac12(\delta_{000\ldots} + \delta_{111\ldots})$在$\Sigma_2$上。对每个$n$，给出一个周期点，其测度接近$\mu$。
:::
