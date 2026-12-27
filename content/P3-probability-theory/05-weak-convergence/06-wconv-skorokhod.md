---
title: 斯科罗霍德表示法
---

弱收敛是关于概率测度的陈述。几乎必然收敛是关于同一个空间上随机变量的陈述，使用起来方便得多：函数极限、Fatou 引理和控制收敛定理都适用。斯科罗霍德表示定理说明，只要恰当选取随机变量，就总能从前者过渡到后者。在直线上，这种选取就是@prop:pspace-quantile-sample的分位数变换。

## 分位数耦合

::: example ex:wconv-quantile-coupling (一个适用于所有概率测度的均匀变量)
设$U$在$(0, 1)$上服从均匀分布，设$F_n$为参数$p = 0.3$的标准化二项计数的分布函数，设$\Phi$为标准正态分布函数。令$X_n = F_n^{-1}(U)$，$X = \Phi^{-1}(U)$。由@prop:pspace-quantile-sample，$X_n$服从计数的分布，$X$服从标准正态分布。这两个随机变量现在定义在同一个空间上，我们可以度量它们相距多远。平均差距$\mathbb{E}|X_n - X| = \int_0^1 |F_n^{-1}(u) - \Phi^{-1}(u)| \, du$也是$F_n$与$\Phi$的图像之间的面积。Go 程序计算这个面积：

| $n$ | $10$ | $100$ | $1000$ |
| --- | --- | --- | --- |
| $\mathbb{E}\lvert X_n - X \rvert$ | $0.1809$ | $0.0565$ | $0.0179$ |

差距按$0.57 / \sqrt{n}$下降。对大多数$u$的取值，阶梯函数$F_n^{-1}$都接近$\Phi^{-1}$，如@fig:wconv-skorokhod所示。
:::

::: figure fig:wconv-skorokhod {fig=p3-wconv-skorokhod width=1.0 panels=3}
参数为$p = 0.3$的标准化二项计数的分位函数$F_n^{-1}(u)$（阶梯线），与正态分位函数$\Phi^{-1}(u)$（虚线）的对比；$u$取值于$[0.005, 0.995]$。（a）$n = 5$。（b）$n = 20$。（c）$n = 100$。图注给出在$u$的网格上的平均差距。
:::

平均差距的两个积分相等，因为它们都度量$F_n$与$\Phi$图像之间区域的面积：一次按水平切片，一次按垂直切片。@exr:wconv-wasserstein要求给出细节。

## 直线上的表示

::: proposition prop:wconv-skorokhod-real (直线上的斯科罗霍德表示)
设$\mu_n \Rightarrow \mu$是$\mathbb{R}$上的概率测度，其分布函数为$F_n$和$F$。在带勒贝格测度的空间$(0, 1)$上，令$X_n(u) = F_n^{-1}(u)$，$X(u) = F^{-1}(u)$。则$X_n$服从$\mu_n$，$X$服从$\mu$；在$F^{-1}$连续的每个$u$处，$X_n(u) \to X(u)$成立。特别地，$X_n \to X$几乎必然成立。
:::

::: proof
它们的分布分别是@prop:pspace-quantile-sample的分布。我们用@prop:rv-quantile-switch的切换规则：$F^{-1}(u) \le x$当且仅当$u \le F(x)$，对$F_n$也同理。设$F^{-1}$在$u$处连续，令$\varepsilon > 0$。$F$的连续点稠密。

下界。选取$F$的连续点$x$，满足$F^{-1}(u) - \varepsilon < x < F^{-1}(u)$。由$F^{-1}(u) > x$，切换规则给出$F(x) < u$。由$F_n(x) \to F(x)$，对所有充分大的$n$也有$F_n(x) < u$，于是$F_n^{-1}(u) > x$。所以$\liminf_n F_n^{-1}(u) \ge F^{-1}(u) - \varepsilon$。

上界。设$u < v < 1$，选取$F$的连续点$y$，满足$F^{-1}(v) < y < F^{-1}(v) + \varepsilon$。切换规则给出$F(y) \ge v > u$。所以对所有充分大的$n$，有$F_n(y) > u$，于是$F_n^{-1}(u) \le y$。所以$\limsup_n F_n^{-1}(u) \le F^{-1}(v) + \varepsilon$。令$v \downarrow u$；由$F^{-1}$在$u$处的连续性，得$\limsup_n F_n^{-1}(u) \le F^{-1}(u) + \varepsilon$。

函数$F^{-1}$非降，因此至多有可数个间断点。可数集的长度为$0$，所以$X_n \to X$几乎必然成立。
:::

在一般空间中不存在分位数函数，但结论仍然成立。这被称为**斯科罗霍德表示定理**。

::: theorem thm:wconv-skorokhod (斯科罗霍德表示定理)
设$S$为波兰空间，$\mu_n \Rightarrow \mu$为$S$上的概率测度。存在一个概率空间以及其上的随机元$X_n$和$X$（取值于$S$），使得$X_n$服从$\mu_n$，$X$服从$\mu$，且$X_n \to X$几乎必然成立。
:::

我们在此不证明一般情形。证明把$S$分成若干小集合，它们是$\mu$的连续集，并像直线上的分位数变换那样，用一个均匀变量同时为所有$n$选取集合。Billingsley 在其著作第二版第6节中给出了证明@billingsley1999。在直线上，我们只需要@prop:wconv-skorokhod-real。

## 用途

这种表示把关于概率测度的证明转化为关于路径的证明。我们给出三个例子。

直线上的连续映射定理。设$X_n \Rightarrow X$，设$h$为 Borel 函数，满足$\mathbb{P}(X \in D_h) = 0$。取@prop:wconv-skorokhod-real中的随机变量$Y_n$和$Y$，分别服从$X_n$和$X$的分布，且$Y_n \to Y$几乎必然成立。在一个零测集之外，$Y \notin D_h$成立，所以$h$在$Y$处连续，从而$h(Y_n) \to h(Y)$。几乎必然收敛蕴含依分布收敛（@thm:pexp-modes第1、3部分）。变量$h(Y_n)$服从$h(X_n)$的分布，所以$h(X_n) \Rightarrow h(X)$。这就是@thm:wconv-mapping在$S = \mathbb{R}$情形下的再次应用。

关于概率测度的 Fatou 不等式。设$X_n \Rightarrow X$。用同样的$Y_n \to Y$和 Fatou 引理（@thm:mct-fatou），
$$ \mathbb{E}|X| = \mathbb{E}|Y| \le \liminf_n \mathbb{E}|Y_n| = \liminf_n \mathbb{E}|X_n| . $$ {#eq:wconv-fatou}

期望的收敛。一致可积（@eq:pexp-ui）只是关于$X_n$分布的条件，所以$Y_n$也继承这一性质。

::: proposition prop:wconv-ui-means (一致可积条件下期望收敛)
设$X_n \Rightarrow X$为随机变量，可能定义在不同的空间上，且族$(X_n)$一致可积。则$X$可积，且$\mathbb{E}[X_n] \to \mathbb{E}[X]$。
:::

::: proof
如@prop:wconv-skorokhod-real那样取$Y_n \to Y$几乎必然成立。族$(Y_n)$一致可积，且几乎必然收敛蕴含依概率收敛。由 Vitali 定理（@thm:pexp-vitali），$Y$可积且$\mathbb{E}[Y_n] \to \mathbb{E}[Y]$。期望只依赖于分布，所以$\mathbb{E}[X_n] \to \mathbb{E}[X]$。
:::

::: example ex:wconv-mean-abs (标准化计数的平均绝对值)
对于参数为$p = 0.3$的标准化二项计数，对所有$n$有$\mathbb{E}[X_n^2] = 1$。在$L^2$中有界的族由@prop:pexp-bounded-lp-ui是一致可积的，$(|X_n|)$也一样。由@thm:wconv-mapping，$|X_n| \Rightarrow |Z|$。由@prop:wconv-ui-means，$\mathbb{E}|X_n| \to \mathbb{E}|Z| = \sqrt{2/\pi} = 0.7979$。Go 程序对$n = 10$、$100$和$1000$分别给出$0.7733$、$0.7954$和$0.7976$。

没有一致可积性，期望可能出错。设$X_n = n$以概率$1/n$取值，其余情况下$X_n = 0$。则$X_n \Rightarrow 0$，但对所有$n$都有$\mathbb{E}[X_n] = 1$。不等式@eq:wconv-fatou在这里是严格的：$0 < 1$。
:::

::: check chk:wconv-skorokhod
1. 设 $\mu_n = \delta_{1/n}$ 和 $\mu = \delta_0$。@prop:wconv-skorokhod-real的变量$X_n$和$X$是什么？
2. 设$\mu_n$为$\{1/n, 2/n, \ldots, 1\}$上的均匀分布，$\mu$为$[0, 1]$上的均匀分布。计算$F_n^{-1}(u)$，并估计$|F_n^{-1}(u) - u|$。
3. $X_n \Rightarrow X$与$\sup_n \mathbb{E}|X_n| < \infty$是否蕴含$\mathbb{E}[X_n] \to \mathbb{E}[X]$？
:::
