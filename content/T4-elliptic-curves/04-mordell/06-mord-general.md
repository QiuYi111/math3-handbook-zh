---
title: 一般情形与韦伊
---

若$f(x) = x^3 + ax^2 + bx + c$无有理根，则$E(\mathbb{Q})$无二阶点，且@sec:mord-weak中的映射不在$\mathbb{Q}$上有定义。通常的做法是扩大域，直到根出现。

## 转到根的域中

设$E$为@eq:mord-integral，设$e_1, e_2, e_3$是$f$在$\mathbb{C}$中的根，并设$K = \mathbb{Q}(e_1, e_2, e_3)$。这是$f$的分裂域，是$\mathbb{Q}$的伽罗瓦扩张，次数至多为 6，其伽罗瓦群为$G$。在$K$上，阶整除 2 的点是$O$以及三点$(e_i, 0)$，所以$E(K)$包含所有这些点。把这四个点构成的群记为$E[2]$。

群$G$通过坐标作用在$E(K)$上，且$\sigma(O) = O$。@prop:glaw-formulas的加法公式系数都是有理数，所以$\sigma(P + Q) = \sigma(P) + \sigma(Q)$。被$G$中所有元素固定的点，其坐标属于$G$的不变域，该域就是$\mathbb{Q}$。

::: lemma lem:mord-kernel (限制到 K 的映射的核)
包含映射$E(\mathbb{Q}) \to E(K)$诱导同态$E(\mathbb{Q})/2E(\mathbb{Q}) \to E(K)/2E(K)$。其核至多有$4^{[K : \mathbb{Q}]} \leq 4^6$个元素。
:::

::: proof
核由这样的点的类组成：这些点$P \in E(\mathbb{Q})$，且$P = 2Q_P$对某个$Q_P \in E(K)$成立。在核的每个类中选取一个这样的$P$，并为每个类选一个$Q_P$。对于$\sigma \in G$，
$$ 2\sigma(Q_P) = \sigma(2Q_P) = \sigma(P) = P = 2Q_P , $$
所以$\sigma(Q_P) - Q_P$属于$E[2]$。这给出一个函数$c_P : G \to E[2]$，且$\sigma \mapsto \sigma(Q_P) - Q_P$。

假设选定的两个点满足$c_P = c_{P'}$。则$R = Q_P - Q_{P'}$对每个$\sigma \in G$都满足$\sigma(R) = R$，所以$R \in E(\mathbb{Q})$。因此$P - P' = 2R$属于$2E(\mathbb{Q})$，于是这两个点的类相同。因此，核中的类单射到函数集$G \to E[2]$，该集合有$4^{|G|}$个元素。
:::

在 A5 的库默尔理论（@thm:kumm-pure）中，函数$c_P$扮演单位根$\sigma(\alpha)/\alpha$的角色：有理点的一半在$\sigma$作用下，变化一个阶整除 2 的点。

论证的另一半是$E(K)/2E(K)$的有限性。在$K$上，曲线是$y^2 = (x - e_1)(x - e_2)(x - e_3)$，并且这个映射
$$ P \mapsto (x - e_1, x - e_2) \in (K^\times/K^{\times 2})^2 $$
推广了$\alpha$。在二阶点上适当定义后，它是$E(K)/2E(K)$上的单射。其像包含在这样一些类中：这些类在$K$的每个不整除$2\Delta$的素数处，赋值都是偶数。这个子群是有限的，因为$K$的类群有限，而且它的单位群是有限生成的。本卷不证明代数数论中的这两个事实。完整论证见 [@silverman2009，第 VIII.1 节和命题 X.1.4]；关于$\mathbb{Q}$上的映射，见第五章。

假定如此，$E(\mathbb{Q})/2E(\mathbb{Q})$映射到一个具有有限核的有限群，因此是有限的。这完成了莫德尔定理的证明：降维定理适用于模型@eq:mord-integral的朴素高度，如@sec:mord-weak所示。本卷中，当曲线有阶为2的有理点时，证明已完成；否则，其依赖于引用的在$K$上的有限性。

## 韦伊定理

安德烈·韦伊在 1929 年的论文中推广了莫德尔定理。他把$\mathbb{Q}$换成任意数域，并把椭圆曲线换成任意亏格的曲线的雅可比簇。

::: theorem thm:mord-weil (椭圆曲线的莫德尔-韦伊定理)
设$K$为数域，$E$为$K$上的椭圆曲线。

(a) 对每个整数$m \geq 2$，群$E(K)/mE(K)$都是有限的。

(b) 群$E(K)$是有限生成的。
:::

(a) 是弱莫德尔-韦伊定理，(b) 是**莫德尔-韦伊定理**。两者都在 [@silverman2009，第 VIII.1 节和第 VIII.6 节] 中证明。(b) 的证明对$K$使用一个高度，该高度用到$K$的每个绝对值，并与下降定理配合。(a) 的证明需要数域$K(E[m])$的类群和单位群。

群 $E(K)$是 $E$在 $K$上的 **Mordell-Weil 群**。由 @thm:fab-structure可知它是 $\mathbb{Z}^r \times E(K)_{\mathrm{tors}}$，且 $r$是 $E$在 $K$上的秩。该群依赖于数域。曲线 $y^2 = x^3 - 2x$属于 @ex:mord-x3-minus-2x，在 $\mathbb{Q}$上的秩为 1。在 $\mathbb{Q}(i)$上它有新的点，例如 $(-2, 2i)$，它是 $(2, 2)$在 $(x, y) \mapsto (-x, iy)$下的像。

::: check chk:mord-general
1. 对于$f(x) = x^3 - 2$，分裂域的次数$[K : \mathbb{Q}]$是多少？
2. 在@lem:mord-kernel的证明中，为何$\sigma(Q_P)$包含于$E(K)$之中？
3. 为什么$(x, y) \mapsto (-x, iy)$将$y^2 = x^3 - 2x$映射到自身？
:::
