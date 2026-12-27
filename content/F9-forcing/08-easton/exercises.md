---
title: 练习
---

在这些练习中，$M$是ZFC的一个可数传递模型。

::: exercise exr:east-second-value {level=1}
设 $2^{\aleph_0} = \aleph_4$。在两个法则允许的情况下，$\aleph_3$、$\aleph_4$、$\aleph_5$、$\aleph_\omega$、$\aleph_{\omega + 1}$、$\aleph_{\omega_1}$ 和 $\aleph_{\omega_2}$ 中哪些基数可以对应 $2^{\aleph_1}$？描述所有允许的值。
:::

::: exercise exr:east-omega-one {level=1}
证明$2^{\aleph_0} = \aleph_{\omega_1}$不违反这两条法则。$2^{\aleph_0}$能否是更小的奇异基数？两条法则允许$2^{\aleph_1}$的最小值是多少？
:::

::: exercise exr:east-cube {level=1}
设$2^{\aleph_0} = \aleph_2$。在ZFC中计算$\aleph_2^{\aleph_0}$和$\aleph_3^{\aleph_0}$。对所有满足$n \ge 2$的n，$\aleph_n^{\aleph_0}$是什么？
:::

::: exercise exr:east-bad-tables {level=1}
这四个方案中有三个不是伊斯顿函数。找出它们，并说明共尾律对哪个基数不成立。

1. $E(\aleph_0) = \aleph_2$和$E(\aleph_1) = \aleph_{\omega_1}$。
2. 对所有$n \in \omega$，$E(\aleph_n) = \aleph_{\omega_n}$。
3. 对所有$n \in \omega$，$E(\aleph_n) = \aleph_{\omega_{n + 1}}$。
4. $E(\aleph_{\omega + 1}) = \aleph_{\omega_5 + \omega}$.
:::

::: exercise exr:east-upper-values {level=2}
设$M$、$\kappa$、$\lambda$和$G$如@thm:east-one所述。

1. 设$\kappa = \aleph_2$，$\lambda = \aleph_{\omega_4}$。求$2^\mu$在$M[G]$中对所有无穷基数$\mu$的值。
2. 证明在$M[G]$中，满足$2^\mu \ne \mu^+$的基数$\mu$恰好是满足$\kappa \le \mu < \lambda$且$\mu^+ \ne \lambda$的基数$\mu$。
:::

::: exercise exr:east-equal-powers {level=2}
设 GCH 在 $M$中成立。找出一个偏序集，使得 $2^{\aleph_0} = 2^{\aleph_1} = \aleph_2$在扩张中成立。在这个模型中，是否存在从 $\mathcal{P}(\omega)$到 $\mathcal{P}(\omega_1)$的双射？
:::

::: exercise exr:east-strict {level=2}
我们寻找一个包含$2^{\aleph_0} < 2^{\aleph_1}$的模型，其中 CH 不成立。

1. 找出一个定义域有两个元素的伊斯顿函数。
2. 对一个合适的$\lambda$，在GCH模型中找出满足$\operatorname{Fn}(\lambda \times \omega, 2)$的模型。你可以用哪个$\lambda$？
:::

::: exercise exr:east-size {level=2}
设GCH成立，且$E$是伊斯顿函数。

1. 设 $\lambda \in \operatorname{dom}(E)$。证明 $|\mathbb{P}_E^{\le \lambda}| = E(\lambda)$。
2. 设 $E(\aleph_n) = \aleph_{n + 2}$ 对所有 $n \in \omega$ 成立。证明 $|\mathbb{P}_E| = \aleph_{\omega + 1}$。
:::

::: exercise exr:east-constant {level=2}
1. 设GCH在$M$中成立。找出一个基数相同的扩张，使得对所有$n \in \omega$，都有$2^{\aleph_n} = \aleph_{\omega + 1}$。求该扩张中的$2^{\aleph_{\omega + 1}}$。
2. 在ZFC中证明：若对所有$n \in \omega$都有$2^{\aleph_n} = \aleph_{\omega + 1}$，则$2^{\aleph_\omega} = \aleph_{\omega + 1}$。
:::

::: exercise exr:east-strong-limit {level=2}
设$\kappa$是一个强极限基数，共尾度为$\omega_1$，且对所有无穷$\mu < \kappa$都有$2^\mu = \mu^+$。证明$\kappa^{\aleph_1} = 2^\kappa = \kappa^+$和$\kappa^{\aleph_0} = \kappa$。
:::

::: exercise exr:east-konig-check {level=2}
由@thm:cof-power-cof可知$\kappa^{\operatorname{cf}(\kappa)} > \kappa$。直接从@alg:east-calculator的步骤证明：对每个通过第一步的表格，其答案都满足此式。对$\kappa = \aleph_\alpha$，令$\aleph_\beta = \operatorname{cf}(\aleph_\alpha)$，并证明其答案大于$\alpha$。
:::

::: exercise exr:east-gimel {level=2}
*吉梅尔函数*把一个无穷基数$\kappa$映到$\kappa^{\operatorname{cf}(\kappa)}$。证明在ZFC中它决定连续函数。

1. 若$\kappa$是正则的，则$2^\kappa = \kappa^{\operatorname{cf}(\kappa)}$。
2. 设$\kappa$是奇异基数，且$\rho = 2^{<\kappa}$。若对某个$\mu < \kappa$有$2^\mu = \rho$，则$2^\kappa = \rho$。否则$2^\kappa = \rho^{\operatorname{cf}(\rho)}$。
:::

::: exercise exr:east-count-lists {level=2 compute=true}
数出由1到6中的四个下标组成、且在$\aleph_0, \aleph_1, \aleph_2, \aleph_3$处满足两条定律的列表。

1. 编写一个程序，测试所有$6^4$列表。
2. 手算这个数。设$a_n(v)$是$\aleph_0, \dots, \aleph_n$中末项下标为$v$的合格列表数。如何从各数$a_n(u)$得到$a_{n + 1}(v)$？
:::

::: exercise exr:east-inaccessible {level=3}
设GCH在$M$中成立，且$\theta$是$M$中的第一个不可达基数。

1. 找出一个基数相同的扩张，使得$\theta$是第一个不可达基数，也是使GCH失效的最小无穷基数。
2. 设对所有正则$\kappa < \theta$都有$E(\kappa) = \kappa^{++}$，且$G$在$\mathbb{P}_E^M$上是$M$-脱殊的。$\theta$在$M[G]$中仍然不可达吗？求$2^\theta$。
:::

::: exercise exr:east-class-countable {level=3}
设$\mathbb{P}$是$M$中所有满足$\operatorname{dom}(p) \subseteq \mathrm{Ord}^M \times \omega$且对所有$(\alpha, n) \in \operatorname{dom}(p)$都有$p(\alpha, n) < \alpha$的有限函数$p$组成的类。序为$\supseteq$。设$G$是$\mathbb{P}$上的滤子，它与$\mathbb{P}$中每个在$M$中以参数可定义且稠密的子类相交；设$M[G]$为所有名字的值的集合。

1. 证明$M[G]$中的每个序数在$M[G]$中都是可数的。
2. 对$M$中的序数$\beta$，设$G_\beta$为所有满足$\operatorname{dom}(p) \subseteq \beta \times \omega$的$p \in G$组成的集合。证明$M[G_\beta]$是ZFC的模型，且$M[G]$是这些模型的并。
3. 证明$\mathcal{P}(\omega)$在$M[G]$中不存在。因此幂集公理不成立。
:::

::: exercise exr:east-silver-two {level=3}
设对所有$\alpha < \omega_1$都有$2^{\aleph_\alpha} = \aleph_{\alpha + 2}$。证明$2^{\aleph_{\omega_1}} \le \aleph_{\omega_1 + 2}$。先证明一个类似@lem:east-next-values的引理，适用于大小至多为$\kappa_\alpha^{++}$的集合$A_\alpha$。
:::

::: exercise exr:east-increasing {level=4 source=shelah1994}
设$\Pi$是定义在$\omega$上、对所有$n$满足$f(n) < \omega_n$的所有函数$f$组成的集合。对$f, g \in \Pi$，若除有限多个$n$外都有$f(n) < g(n)$，则记$f <^* g$。

1. 设$B \subseteq \Pi$，$|B| \le \aleph_\omega$。求一个$g \in \Pi$，使所有$f \in B$满足$f <^* g$。
2. 在$\Pi$中构造序列$(f_\xi)_{\xi < \omega_{\omega + 1}}$，使所有$\eta < \xi$满足$f_\eta <^* f_\xi$。
3. 假设$2^{\aleph_\omega} = \aleph_{\omega + 1}$。证明可以选取此序列，使每个$h \in \Pi$对某个$\xi$满足$h <^* f_\xi$。
4. 我们对第3部分的证明用到了关于$2^{\aleph_\omega}$的假设。Shelah在ZFC中证明：存在一个无限集$A \subseteq \omega$，使得对$n \in A$这些$\omega_n$的乘积中有一个长度为$\omega_{\omega + 1}$的序列，且具有这两个性质。请在原文中阅读这一点。设$C$为该乘积中的函数集合，使该乘积的每个函数都$<^*$某个$C$中的成员。利用Shelah的定理，证明$|C| \ge \aleph_{\omega + 1}$。
:::

::: exercise exr:east-lean {level=2 lean=true}
借助Mathlib，用Lean证明@prop:east-laws的两条定律。然后由第二条定律证明$2^{\aleph_0} \ne \aleph_\omega$。
:::

## 讨论

- 向朋友解释为什么$2^{\aleph_0}$可以是$\aleph_{\omega + 1}$，却绝不能是$\aleph_\omega$。
- 两个建筑工人盖同一栋房子，其中一人毁掉了另一人的工作。伊斯顿引理对两个偏序集说了什么？
- *讲一讲。*用@ex:east-table的表格说明$\aleph_1$处的一个值如何改变更大基数处的值。
- GCH是自然的规律吗？本章中哪个模型在你看来最自然？为什么？
- 项目：为程序写一个更长的表格，含一个奇异值和一个跳跃，并在运行前预测它对十个幂级的答案。
