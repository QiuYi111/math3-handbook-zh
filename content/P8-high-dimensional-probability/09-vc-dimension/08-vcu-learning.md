---
title: 样本能教给我们什么
---

设每个$f \in \mathcal{F}$是某个可能决策的成本。我们希望选出一个平均成本$Pf$较小的决策，但我们只知道样本。自然的规则是取在样本上最好的决策。一致律说明了这有多好。

::: proposition prop:vcu-learning (样本中表现最好的) {lean="none: Mathlib has no uniform law for a class of functions"}
让$\mathcal{F}$遵循上确界的取法，设$\eta \ge 0$，并设$\hat f \in \mathcal{F}$随样本而定，满足$P_N \hat f \le \inf_{f \in \mathcal{F}} P_N f + \eta$。那么对每个样本
$$ P \hat f \le \inf_{f \in \mathcal{F}} Pf + 2 \sup_{f \in \mathcal{F}} \lvert P_N f - Pf \rvert + \eta . $$ {#eq:vcu-learning}
如果$P \hat f$是随机变量，则$\mathbb{E} \, P\hat f \le \inf_{f \in \mathcal{F}} Pf + 2R_N(\mathcal{F}) + \eta$。
:::

$P \hat f$中是对一个新点取平均，取的是本样本选出的函数。无论对样本还是对$P$，最优函数都未必存在，所以命题允许误差$\eta$。当$\eta > 0$时，存在可测的选取方式：在可数子类的一个列表中取第一个好函数。

::: proof
设$\Delta$为@eq:vcu-learning中的上确界。对每个$f \in \mathcal{F}$
$$ P \hat f \le P_N \hat f + \Delta \le P_N f + \eta + \Delta \le Pf + \eta + 2 \Delta , $$
对$f$取下确界，即得第一个结论。第二个结论用$P \hat f \le P_N \hat f + \sup_g (Pg - P_N g) \le P_N f + \eta + \sup_g (Pg - P_N g)$并取平均即得。这里$\mathbb{E} P_N f = Pf$，而对函数类$-g$，由@thm:vcu-symmetrization可知，上确界的平均至多为$2R_N(\mathcal{F})$，因为符号$-\varepsilon_i$与符号$\varepsilon_i$同分布。
:::

::: example ex:vcu-rule (最佳半平面)
数据是相互独立的点对$(X_i, Y_i)$，服从$P$在$\mathbb{R}^2 \times \{0, 1\}$上的分布，其中$X_i$有密度。集合$A$是一个规则：它在$1$上取值为$A$，在别处取值为$0$。若$\mathbf{1}_A(x) \ne y$，其代价为$f_A(x, y) = 1$，否则为$0$，所以$P f_A$就是出错的概率。对固定样本，只要$(\mathbf{1}_A(X_i))_i$已知，代价向量$f_A(X_i, Y_i)$就已知。因此对所有半平面合起来，至多有$c(N)$个向量，其中$c(N)$来自@eq:vcu-count。如@eq:vcu-one-sided所述，在$N = 10{,}000$个点上选出的最佳半平面，其错误概率在平均意义下至多比最佳半平面高$2 \sqrt{2 \log c(N)/N} < 0.122$。这对每个这样的分布$P$都成立。
:::

由@thm:vcu-characterization可知，对于无穷维的类，这个论证不能对所有分布给出界。C12（机器学习的数学）讨论的是能学到什么的问题。

## 一个有限集，它与每个大集合都相交

对一个集合，若$P(A) \ge \varepsilon$，则$N$个点的样本与它不相交的概率至多为$(1 - \varepsilon)^N \le e^{-\varepsilon N}$。对整个类来说，代价是取对数。

::: proposition prop:vcu-net (每个大集合中都有的点) {lean="none: Mathlib has no VC dimension of an infinite class"}
设$\mathcal{A}$按上确界的规则取，且VC维有限，为$d \ge 1$。设$P$是$S$上的分布，$0 < \varepsilon \le 1$，且
$$ N \ge \frac{80 \, d}{\varepsilon} \log \frac2\varepsilon . $$ {#eq:vcu-net-size}
那么除了一个概率至多为$\frac12$的事件外，$N$个点的样本与每个满足$P(A) \ge \varepsilon$的$A \in \mathcal{A}$都相交。特别地，存在一个至多含$N$个点的集合，它与所有这些集合都相交。
:::

这样的集合叫该类的$\varepsilon$-网。它不是@def:rmn-covering意义下的网，那里的网是用点周围的球覆盖一个度量空间。点数不依赖于$S$或$\mathcal{A}$的大小。对$\varepsilon = 0.01$和平面中的矩形（$d = 4$），@eq:vcu-net-size要求$169{,}547$个点，而常数$80$离最优值还差得很远。

均匀分布的情形需要误差低于$\varepsilon$，因此大约需要$\varepsilon^{-2}$个点。证明（@exr:vcu-net）再次用到了第二个样本。如果第一个样本没有取到$A$，而第二个样本在$A$中有$h$个点，那么按随机符号交换，把全部$h$个点都放进第二个样本的概率只有$2^{-h}$。

::: check chk:vcu-learning
1. 设$\mathcal{F}$包含$M$个规则的代价，且$0 \le f \le 1$。对$\eta = 0$估计$\mathbb{E} \, P \hat f - \min_f Pf$的上界。
2. 设$\mathcal{A}$包含$[0, 1]$的所有有限子集作为规则，设$X_i$在$[0, 1]$上服从均匀分布，且总有$Y_i = 1$。样本上哪个规则最好？它的错误概率是多少？
3. 对$[0, 1]$中的区间$[a, b]$和均匀分布，给出一个至多含$1/\varepsilon$个点的集合，它与每个长度不小于$\varepsilon$的区间都相交。
:::
