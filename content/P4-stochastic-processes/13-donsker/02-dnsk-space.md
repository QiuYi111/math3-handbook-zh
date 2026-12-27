---
title: 连续路径的空间
---

随机路径就是函数空间中的一个随机点。我们使用$x : [0, 1] \to \mathbb{R}$上连续函数构成的空间$C[0, 1]$，其范数为$\lVert x \rVert_\infty = \max_{t \le 1} \lvert x(t) \rvert$。如果两条路径在每个时刻都彼此接近，就说它们相互接近。

## 空间中的法则

空间$C[0, 1]$是完备的（@cor:cmpl-continuous-functions）且可分的（@cor:sw-separable）。因此它是波兰空间，P3中的弱收敛理论适用于它。

它的博雷尔σ-代数由坐标$x \mapsto x(t)$生成。证明与@prop:bmc-borel-cylinder的证明相同。由连续性$\lVert x - y \rVert_\infty = \sup_{t \in \mathbb{Q} \cap [0, 1]} \lvert x(t) - y(t) \rvert$，因此每个闭球都是关于坐标的事件。由可分性，每个开集都是可数个闭球的并。这带来两个结果。

- 如果过程$(X_t)_{0 \le t \le 1}$的所有路径都连续，它就是$C[0, 1]$中的随机元。如果只有几乎所有的路径连续，就在零事件上令$X = 0$。特别地，$\widetilde{W}_n$和$B$都是$C[0, 1]$中的随机元。$B$的分布是$C[0, 1]$上的维纳测度。
- 具有相同有限维分布的两个$C[0, 1]$是相等的，因为事件$\{x(t_1) \in A_1, \ldots, x(t_m) \in A_m\}$构成一个生成σ-代数（@thm:pspace-law-unique）的π-系统。

因此有限维分布确定了路径的分布，但不能控制路径的极限。

::: example ex:dnsk-tent (一个不断逃走的帐篷)
当$n \ge 2$时，令$x_n$在$[0, \frac2n]$之外等于$0$，并在此区间上令其图像是一个在$\frac1n$处高度为$1$的帐篷。于是对每个$t$，都有$x_n(t) \to 0$。所以所有常路径$X_n = x_n$的有限维分布都收敛到路径$0$的分布。但$\max_t x_n(t) = 1$对所有$n$成立，而且路径$0$的最大值是$0$。因此，根据下面的映射定理，$X_n$的分布不弱收敛到路径$0$在$C[0, 1]$上的分布。
:::

## 泛函

我们希望了解像 $\max_t \widetilde{W}_n(t)$ 这样的数的规律。设 $h : C[0, 1] \to \mathbb{R}$ 为一个博雷尔函数，设 $D_h$ 为 $h$ 在其中不连续的路径集合。根据映射定理（@thm:wconv-mapping），$X_n \Rightarrow X$ 在 $C[0, 1]$ 上以及 $\mathbb{P}(X \in D_h) = 0$ 给出 $h(X_n) \Rightarrow h(X)$。

::: example ex:dnsk-functionals (连续与不连续)
1. 最大值是连续的：$\lvert \max x - \max y \rvert \le \lVert x - y \rVert_\infty$。同样的结论对$\min x$、$\max \lvert x \rvert$和$x(1)$也成立。对每个连续的$f$，积分$\int_0^1 f(x(t)) \, dt$是连续的，因为$f$在有界区间上一致连续。
2. 停留在零以上的时间$A(x) = \lambda\{t \in [0, 1] : x(t) > 0\}$在勒贝格测度$\lambda$下不连续。常路径$\frac1n$收敛到路径$0$，但$A(\frac1n) = 1$和$A(0) = 0$。
3. 最后一个零点$g(x) = \sup\{t \in [0, 1] : x(t) = 0\}$在$\sup \emptyset = 0$下不连续。设$x(t) = \lvert t - \frac12 \rvert$。路径$x + \frac1n$没有零点，且$g(x) = \frac12$。
:::

对于后两个情况，我们必须证明$B$几乎必然避开坏路径。这在@sec:dnsk-uses中完成。

我们还需要一条规则，处理两条彼此接近的随机路径。P3对实随机变量和常数极限就有这样的规则（@thm:wconv-slutsky）。

::: lemma lem:dnsk-close (相近的随机元有相同的极限)
设对每个$n$，$X_n$和$Y_n$都是同一个概率空间上可分度量空间$(M, d)$中的随机元。如果$X_n \Rightarrow X$且$d(X_n, Y_n) \to 0$依概率成立，那么$Y_n \Rightarrow X$。
:::

::: proof
这个空间可分，所以$d(X_n, Y_n)$是随机变量。设$f$以$c$为界，且是利普希茨函数，常数为$L$。对每个$\varepsilon > 0$，
$$ \lvert \mathbb{E} f(X_n) - \mathbb{E} f(Y_n) \rvert \le L \varepsilon + 2c \, \mathbb{P}\big(d(X_n, Y_n) > \varepsilon\big) . $$
因此，对每个$\varepsilon$，左边的上极限至多为$L \varepsilon$，且等于$0$。所以对每个有界利普希茨函数$f$，都有$\mathbb{E} f(Y_n) \to \mathbb{E} f(X)$。这是@thm:wconv-portmanteau的第2部分。
:::

::: lean lem:dnsk-close
:::

::: check chk:dnsk-space
1. 这个集合$\{x \in C[0, 1] : x(t) \le 1 \text{ for all } t\}$是否闭合？弱收敛对其概率给出了哪个不等式？
2. 函数$x \mapsto \int_0^1 x(t)^2 \, dt$在$C[0, 1]$上是否连续？
3. 找出一条路径 $x$，使得 $x(0) = 0$ 和 $A(x) = \frac12$ 在该路径上，函数 $A$ 连续。
:::
