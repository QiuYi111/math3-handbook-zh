---
title: 平均值大还不够
---

对于计数$X$，一阶矩法给出$\mathbb{P}(X > 0) \le \mathbb{E} X$（@eq:fmm-first-moment），但平均值大并不能给出下界（@sec:fmm-limits）。方差可以给出下界。

## 二阶矩界

方差$\operatorname{Var} X = \mathbb{E}[(X - \mathbb{E} X)^2] = \mathbb{E}[X^2] - (\mathbb{E} X)^2$衡量$X$在其均值周围的离散程度。切比雪夫不等式（@thm:chebyshev-inequality）表明，对每个$t > 0$都有$\mathbb{P}(\lvert X - \mathbb{E} X \rvert \ge t) \le \operatorname{Var} X / t^2$。

::: theorem thm:smm-second-moment (二阶矩界)
设$X$是满足$\mathbb{E}[X^2] < \infty$和$\mathbb{E} X > 0$的随机变量，则
$$ \mathbb{P}(X = 0) \le \mathbb{P}\bigl(\lvert X - \mathbb{E} X \rvert \ge \mathbb{E} X\bigr) \le \frac{\operatorname{Var} X}{(\mathbb{E} X)^2} . $$ {#eq:smm-second-moment}
更一般地，对每个$\varepsilon > 0$，
$$ \mathbb{P}\bigl(\lvert X - \mathbb{E} X \rvert \ge \varepsilon \, \mathbb{E} X\bigr) \le \frac{\operatorname{Var} X}{\varepsilon^2 (\mathbb{E} X)^2} . $$ {#eq:smm-concentration}
:::

::: proof
若$X = 0$，则$\lvert X - \mathbb{E} X \rvert = \mathbb{E} X$，所以事件$\{X = 0\}$包含于事件$\{\lvert X - \mathbb{E} X \rvert \ge \mathbb{E} X\}$。由此得到第一个不等式。取$t = \varepsilon \, \mathbb{E} X > 0$的切比雪夫不等式给出@eq:smm-concentration，取$\varepsilon = 1$给出@eq:smm-second-moment中的第二个不等式。
:::

::: lean thm:smm-second-moment
:::

现在设$X = X_n$依赖于参数$n$，就像$G(n, p)$中$K_4$的副本数那样。若随着$n \to \infty$，$\mathbb{P}(E_n) \to 1$成立，则称事件$E_n$**以高概率**成立，记作 whp。若$\operatorname{Var} X_n = o((\mathbb{E} X_n)^2)$，则由@eq:smm-second-moment可知，$X_n > 0$以高概率成立。而@eq:smm-concentration表明，$X_n / \mathbb{E} X_n$依概率收敛到1（@def:convergence-in-probability）。

**二阶矩法**分三步证明某个计数以高概率为正。首先，把$X$写成指示变量之和，并计算$\mathbb{E} X$。其次，估计$\operatorname{Var} X$。第三，证明$\operatorname{Var} X = o((\mathbb{E} X)^2)$，并应用@thm:smm-second-moment。与一阶矩法共用时，它常能找到一个阈值，在阈值处某种结构的概率从0跳到1。

## 计数的方差

第二步是主要工作。设$X = \sum_{i \in I} \mathbf{1}_{A_i}$，其中$A_i$表示事件是否发生，$I$是有限的指标集。由和的方差公式（@thm:variance-of-sum），
$$ \operatorname{Var} X = \sum_{i \in I} \operatorname{Var} \mathbf{1}_{A_i} + \sum_{i \ne j} \operatorname{Cov}(\mathbf{1}_{A_i}, \mathbf{1}_{A_j}) , $$
其中第二个和是对不同下标的无序对求和，每一对配对求和。对于两两独立的事件，所有协方差都为零（@prop:indep-variance-pairwise）。

::: definition def:smm-delta (依赖对的总和)
设$I$为有限集，$(A_i)_{i \in I}$为一族事件。设$\sim$是$I$上的对称关系，满足$i \not\sim i$，且只要$i \ne j$与$i \not\sim j$，$A_i$和$A_j$就相互独立。则
$$ \mu = \sum_{i \in I} \mathbb{P}(A_i) , \qquad \Delta = \sum_{(i, j) : \, i \sim j} \mathbb{P}(A_i \cap A_j) , $$
其中$\Delta$是有序对的求和。这里$i \sim j$读作“$i$和$j$可能相关”。
:::

::: lean def:smm-delta
:::

可以取更大的关系，此时$\Delta$也更大。在随机图$G(n, p)$中，事件$A_S$，即顶点集$S$张成一个$K_4$的副本，只依赖于$S$内部的边。自然的关系定义如下：当$S \ne T$且这两个集合有公共边时，令$S \sim T$，也就是当$\lvert S \cap T \rvert \ge 2$时。

::: proposition prop:smm-variance-indicators (计数的方差)
设$X = \sum_{i \in I} \mathbf{1}_{A_i}$，其中$\mu$和$\Delta$如@def:smm-delta所述。则$\mathbb{E} X = \mu$，并且
$$ \operatorname{Var} X \le \mu + \Delta . $$ {#eq:smm-var-delta}
所以，如果$\mu > 0$，那么$\mathbb{P}(X = 0) \le 1/\mu + \Delta / \mu^2$是成立的。
:::

::: proof
期望的线性性质给出$\mathbb{E} X = \mu$。在上面$\operatorname{Var} X$的公式中，每一项的方差都不超过$\mathbb{P}(A_i)(1 - \mathbb{P}(A_i)) \le \mathbb{P}(A_i)$，它们的和至多为$\mu$。对于满足$i \ne j$和$i \not\sim j$的一对事件，它们相互独立，因此协方差为 0。对于满足$i \sim j$的一对事件，协方差为$\mathbb{P}(A_i \cap A_j) - \mathbb{P}(A_i) \mathbb{P}(A_j) \le \mathbb{P}(A_i \cap A_j)$。这些协方差项的和至多为$\Delta$。这就证明了@eq:smm-var-delta。最后一条结论由@eq:smm-second-moment与$\mathbb{E} X = \mu$得到。
:::

::: lean prop:smm-variance-indicators
:::

所以当计数为正时，该计数以高概率成立。
$$ \mu \to \infty \quad \text{and} \quad \Delta = o(\mu^2) . $$ {#eq:smm-mu-delta}
第二个条件说明，依赖对很少出现。@fig:smm-delta展示了$K_4$的各个副本之间的依赖对。

::: figure fig:smm-delta {fig=d4-smm-delta width=1}
$G(n, p)$中两个4元点集$S$（实线边）和$T$（虚线边）。（a）它们共享一个三角形，并且两个$K_4$副本同时出现的概率为$p^9$。（b）它们共享一条边，对应的概率为$p^{11}$。（c）它们只共享一个顶点，没有公共边，对应的概率为$p^{12} = \mathbb{P}(A_S) \mathbb{P}(A_T)$。只有情形（a）和（b）计入$\Delta$。
:::

## $K_4$的副本数的上界

对于$G(100, p)$中$K_4$的副本数$X$，其均值和二阶矩都有精确公式。两个4元点集若有$s$个公共顶点，共张成$12 - \binom{s}{2}$条边，这样的有序对共有$\binom{100}{4} \binom{4}{s} \binom{96}{4 - s}$个。所以
$$ \mathbb{E}[X^2] = \sum_{s = 0}^{4} \binom{100}{4} \binom{4}{s} \binom{96}{4 - s} \, p^{12 - \binom{s}{2}} . $$
@fig:smm-chebyshev比较了当$p = c \cdot 100^{-2/3}$时$\mathbb{P}(X = 0)$的三个上界。对于$c = 2$，均值为$2.51$，由@eq:smm-second-moment给出$\mathbb{P}(X = 0) \le 0.589$。对于$c = 3$，均值为$28.59$，得到的上界为$0.114$。

::: figure fig:smm-chebyshev {fig=d4-smm-chebyshev width=1}
当$p = c \cdot 100^{-2/3}$时，$G(100, p)$中没有$K_4$的概率的上界。一阶矩给出下界$1 - \mathbb{E} X$。@thm:smm-second-moment给出上界$\operatorname{Var} X / (\mathbb{E} X)^2$，该上界在$c = 4$处降至$0.052$。两个上界中较小的$\operatorname{Var} X / \mathbb{E}[X^2]$，就是@sec:smm-paley给出的界。图中的点表示在400个采样图中没有$K_4$的比例（随机种子为4）。
:::

在$c = 1.5$附近，两个矩方法都判定不了。

::: check chk:smm-opening
1. 一个非负随机变量$X \ge 0$满足$\mathbb{E} X = 10$和$\operatorname{Var} X = 20$。@thm:smm-second-moment对$\mathbb{P}(X = 0)$和对$\mathbb{P}(5 < X < 15)$分别给出了什么结论？
2. 设$A_1, \dots, A_m$为相互独立的事件，每个事件的概率为$q$。当关系为空时，$\mu$和$\Delta$分别是多少？@prop:smm-variance-indicators给出的界是多少？
3. 两个4元顶点集共享三个顶点。为什么它们各自张成$K_4$的两个事件不独立？
:::
