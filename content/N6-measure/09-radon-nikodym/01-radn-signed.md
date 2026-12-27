---
title: 带符号测度
---

设$f(x) = \pi \cos \pi x + \frac12$在$X = [0, 3]$上，如@fig:radn-opening所示，对每个博雷尔集$A \subseteq X$定义$\nu(A) = \int_A f \, dm$。函数$f$是连续的，因此可积，且$\nu([0, x]) = F(x) = \sin \pi x + \frac{x}{2}$。有些值为正，有些为负：
$$ \nu([0, 3]) = \tfrac32 , \qquad \nu([0, x_0]) = \sin \pi x_0 + \tfrac{x_0}{2} \approx 1.263 , \qquad \nu([x_0, 2 - x_0]) = 1 - x_0 - 2 \sin \pi x_0 \approx -1.525 , $$
其中$x_0 = \frac1\pi \arccos(-\frac{1}{2\pi}) \approx 0.551$是$f$的第一个零点。若$A_1, A_2, \dots$互不相交，且并集为$A$，则$\sum_k \int |f| \mathbf{1}_{A_k} \, dm = \int_A |f| \, dm < \infty$，因此@cor:mct-series-signed给出$\nu(A) = \sum_k \nu(A_k)$。所以$\nu$是可数可加的，和测度一样，但它可正可负。

::: definition def:radn-signed (有符号测度)
设$(X, \mathcal{A})$为一个可测空间。在$\mathcal{A}$上的**有符号测度**是映射$\nu : \mathcal{A} \to \mathbb{R}$，满足$\nu(\emptyset) = 0$，且对任意一组不相交的集合序列$A_1, A_2, \dots \in \mathcal{A}$，级数$\sum_k \nu(A_k)$收敛且
$$ \nu\Big( \bigcup_{k=1}^{\infty} A_k \Big) = \sum_{k=1}^{\infty} \nu(A_k) . $$
:::

本章中，有符号测度只取实数值，因此是有限的。有些书也允许有符号测度取$+\infty$或$-\infty$之一，但不能同时取两者。Hahn 和 Jordan 的定理对这类测度同样成立，证明只需稍作修改[@folland1999, 第3.1节]。并集与集合的顺序无关，因此上述级数按任何顺序都收敛。由黎曼关于重排的定理，它还绝对收敛。

::: example ex:radn-signed-kinds (两种有符号测度)
1. 若$\mu_1$和$\mu_2$是$\mathcal{A}$上的有限测度，则$\nu = \mu_1 - \mu_2$是有符号测度。例如$\mathcal{B}(\mathbb{R})$上的$\delta_0 - \delta_1$，给包含$0$但不包含$1$的集合赋值$+1$。
2. 若$\mu$是测度，且$f$关于$\mu$可积，则$\nu(A) = \int_A f \, d\mu$是有符号测度，理由同上文。我们记作$\nu = f \cdot \mu$，就像@prop:mct-density-measure中的密度$f \ge 0$那样。
:::

这两种类型其实相同。@thm:radn-jordan把每个有符号测度写成两个有限测度之差。它还说明，对 Hahn 分解$(P, N)$有$\nu = (\mathbf{1}_P - \mathbf{1}_N) \cdot |\nu|$，所以$\nu$关于$|\nu|$有密度。对 σ-有限的$\mu$，@thm:radn-radon-nikodym表明：存在可积的$f$使$\nu = f \cdot \mu$成立，当且仅当$|\nu| \ll \mu$。

有符号测度保留了由可加性推出的规则。若$A \subseteq B$，则$\nu(B \setminus A) = \nu(B) - \nu(A)$。@thm:salg-continuity的证明只用到可加性和有限值，所以也适用于$\nu$：若$A_n$递增到$A$，或递减到$A$，则$\nu(A_n) \to \nu(A)$。但$\nu$不是单调的。在例子中，$[0, x_0] \subseteq [0, 2 - x_0]$，且$\nu([0, x_0]) > 0 > \nu([0, 2 - x_0]) \approx -0.263$。

::: definition def:radn-positive-set (正集、负集和零集)
设$\nu$是$\mathcal{A}$上的有符号测度。若对每个满足$E \subseteq P$的$E \in \mathcal{A}$，都有$\nu(E) \ge 0$，则称集合$P \in \mathcal{A}$是$\nu$的**正集**。若对每个这样的$E \subseteq N$，都有$\nu(E) \le 0$，则称集合$N \in \mathcal{A}$是**负集**。若一个集合既是正集又是负集，则它是$\nu$的零集。
:::

条件是针对所有可测子集的。满足$\nu(A) > 0$的集合未必是正集，满足$\nu(A) = 0$的集合未必是零集：$\delta_0 - \delta_1$给$\{0, 1\}$赋值$0$。对$\nu = f \cdot \mu$，集合$\{f \ge 0\}$是正集，$\{f \le 0\}$是负集，因为$\int_E f \, d\mu$在$E$上与$f$同号。在例子中，正集$\{f \ge 0\}$是$[0, x_0] \cup [2 - x_0, 2 + x_0]$。

正集的可测子集是正集。正集的可数并$P_1, P_2, \dots$仍是正集。对$E \subseteq \bigcup_k P_k$，集合$E_k = E \cap P_k \setminus (P_1 \cup \dots \cup P_{k-1})$互不相交，并集为$E$，且$E_k \subseteq P_k$，因此$\nu(E) = \sum_k \nu(E_k) \ge 0$。负集也一样。

::: check chk:radn-signed
1. 对于$\mathcal{B}(\mathbb{R})$上的$\nu = \delta_0 - \delta_1$，找出一个正集和一个负集，使它们的并集为$\mathbb{R}$。
2. 设$[0, 3]$上有$\nu = f \cdot m$，其中$f(x) = \pi \cos \pi x + \frac12$。求$\nu([2, 3])$。$[2, 3]$是正集吗？
3. 证明一个有符号测度是有限可加的。
:::
