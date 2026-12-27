---
title: Federer 定理与 Gauss-Green 公式
---

约化边界由测度$D1_E$定义。我们能否仅从集合$E$求出它，而不求导？只需在每个点处求$E$的密度。

::: definition def:fper-essential (密度点$t$，本质边界)
设$E \subset \mathbb{R}^n$是可测的。对于$0 \le t \le 1$，令
$$ E^{(t)} = \Big\{ x \in \mathbb{R}^n : \lim_{r \to 0} \frac{|E \cap B(x, r)|}{|B(x, r)|} = t \Big\} . $$ {#eq:fper-density-set}
$E$的**本质边界**是$\partial^eE = \mathbb{R}^n \setminus (E^{(0)} \cup E^{(1)})$。
:::

集合$E^{(1)}$是测度意义下的内集，集合$E^{(0)}$是外集。在零测集上改变$E$，这些集合不变。由@thm:ldiff-density，$E$的几乎每个点都在$E^{(1)}$中，其他几乎每个点都在$E^{(0)}$中。因此$|\partial^eE| = 0$。该商函数关于$x$和$r$都是连续的，所以这些集合都是 Borel 集。

::: theorem thm:fper-federer (费雷德ер)
设$E \subset \mathbb{R}^n$在开集$U$中可测且具有局部有限周长。则
$$ \partial^*E \subset U \cap E^{(1/2)} \subset U \cap \partial^eE \qquad \text{and} \qquad \mathcal{H}^{n-1} \big( (U \cap \partial^eE) \setminus \partial^*E \big) = 0 . $$ {#eq:fper-federer}
:::

::: proof
对于$n = 1$，三个集合都由@prop:fper-line的端点构成。令$n \ge 2$。对于$x \in \partial^*E$，@thm:fper-degiorgi的第一部分给出$|E_{x,r} \cap B(0, 1)| \to |H_\nu \cap B(0, 1)| = \frac{\omega_n}{2}$。因此$x \in E^{(1/2)}$。第二个包含关系是$\partial^eE$的定义。

*零测集。* 设$V \Subset U$。Borel 集$V \cap \partial^*E$关于$\mathcal{H}^{n-1}$有有限测度$P(E; V)$。由@cor:hcov-density-bounds，它对$\mathcal{H}^{n-1}$-几乎每个$x \in V \setminus \partial^*E$，其$n - 1$维密度为$0$。由@thm:fper-degiorgi，这意味着$r^{1-n} P(E; B(x, r)) \to 0$。设$x$为此类点，并令$g(r) = \frac{|E \cap B(x, r)|}{|B(x, r)|}$。相对等周不等式（@thm:fper-relative）给出
$$ \min \big( g(r), 1 - g(r) \big)^{(n-1)/n} \le C(n) \, \frac{P(E; B(x, r))}{(\omega_n r^n)^{(n-1)/n}} \to 0 . $$ {#eq:fper-dichotomy}
所以当$r$足够小时，要么$g(r) < \frac14$，要么$g(r) > \frac34$。函数$g$连续，因此不能从一个范围跳到另一个范围。当$r$足够小时，它始终停留在其中一个范围，并趋于$0$或$1$。因此$x \notin \partial^eE$。可数个集合$V$覆盖$U$。
:::

所以这三条边界对测度$\mathcal{H}^{n-1}$而言相同，但作为集合可以不同。对正方形，$\partial^*Q$和$Q^{(1/2)}$是去掉角点的四条开边。一个角点的密度为$\frac14$，所以它属于$\partial^eQ$，不属于另外两个。尖点$0$在@ex:fper-corner中的点密度为$0$，所以它不属于这三个集合中的任何一个。

::: corollary cor:fper-gauss-green (高斯-格林公式)
设 $E$ 在 $U$ 中具有局部有限周长。则
$$ \int_E \operatorname{div} X \, dx = \int_{\partial^*E} X \cdot \nu_E \, d\mathcal{H}^{n-1} $$ {#eq:fper-gauss-green}
对$U$上每一个支集紧致且属于$C^1$类或为 Lipschitz 的$X$，上式成立。若$E$有界且$P(E) < \infty$，则它对每个$X \in C^1(\mathbb{R}^n; \mathbb{R}^n)$都成立。对$\partial^*E$的积分也可取在$U \cap E^{(1/2)}$或$U \cap \partial^eE$上。
:::

::: proof
将@eq:fper-structure代入@eq:fper-normal；后者对 Lipschitz 场也成立。对集合$E$，用截断函数去乘$X$，该截断函数在$E$的闭包附近等于$1$。最后一句话是@thm:fper-federer。
:::

这是所有有限周长集合的**Gauss-Green 公式**。对集合$E$，场$X(x) = x$给出$n |E| = \int_{\partial^*E} x \cdot \nu_E \, d\mathcal{H}^{n-1}$。

有一个逆命题，我们不加证明地陈述：若$\mathcal{H}^{n-1}(K \cap \partial^eE) < \infty$对每一个紧集$K \subset U$成立，则$E$在$U$中具有局部有限周长。因此，一个集合的密度决定了其周长是否有限。费德勒证明了该结论适用于$\mathbb{R}^n$中的集合[@federer1969]。形式$U$如下：对于一个闭包在$U$内的球$B$，将其应用于$E \cap B$，因为$\partial^e(E \cap B) \subset (\overline{B} \cap \partial^eE) \cup \partial B$。

## 并集和交集

@fig:fper-union展示两个集合及其边界的部分。$\partial^*E$中位于$F$内部的部分是$E \cap F$的边界的一部分，位于$F$外部的部分是$E \cup F$的边界的一部分。法向量相反的公共部分不属于任何一个边界。

::: figure fig:fper-union {fig=n20-fper-union width=0.95}
(a) 一个正方形$E$和一个圆盘$F$。外圈是$E \cup F$的边界，内圈是$E \cap F$的边界。两者长度之和为$P(E) + P(F)$。(b) 两个有一条公共边的正方形。并集的边界不含这条公共边，且$E \cap F$是零测集。
:::

::: proposition prop:fper-union (并集和交集)
对于可测集 $E$ 和 $F$ 及每个开集 $U$
$$ P(E \cup F; U) + P(E \cap F; U) \le P(E; U) + P(F; U) . $$ {#eq:fper-union}
:::

::: proof
我们可以假设右边是有限的。$u_h$和$v_h$在$U$中近似$1_E$和$1_F$，如@thm:fper-approximation所示。令$M_h = \max(u_h, v_h)$和$m_h = \min(u_h, v_h)$。这些函数在$U$的紧子集上是利普希茨连续的。在开集$\{u_h > v_h\}$和$\{u_h < v_h\}$中，函数$M_h$和$m_h$的梯度是$u_h$和$v_h$的梯度，顺序可能不同。在$\{u_h = v_h\}$的几乎每一个点处，有$\nabla u_h = \nabla v_h$，因为该集合中满足$\nabla(u_h - v_h) \ne 0$的点构成一个属于类$C^\infty$的曲面，这是一个零测集。所以
$$ |\nabla M_h| + |\nabla m_h| = |\nabla u_h| + |\nabla v_h| \qquad \text{almost everywhere in } U . $$ {#eq:fper-max-min}
此外，$M_h \to \max(1_E, 1_F) = 1_{E \cup F}$且$m_h \to 1_{E \cap F}$，以上均按$L^1_{\mathrm{loc}}(U)$中的收敛理解，因为$|\max(a, b) - \max(a', b')| \le |a - a'| + |b - b'|$；最小值情形同理。由@prop:fper-semicontinuous，
$$ P(E \cup F; U) + P(E \cap F; U) \le \liminf_{h \to \infty} \int_U \big( |\nabla M_h| + |\nabla m_h| \big) \, dx = P(E; U) + P(F; U) . $$
:::

取补集后，同样的估计对$E \setminus F = E \cap (\mathbb{R}^n \setminus F)$成立。由归纳法得$P(E_1 \cup \dots \cup E_k) \le P(E_1) + \dots + P(E_k)$。

::: example ex:fper-dense (周长为有限值的稠密集合)
设$q_1, q_2, \dots$为$\mathbb{R}^2$中坐标为有理数的点，并令
$$ E = \bigcup_{j \ge 1} B(q_j, 2^{-j}) . $$ {#eq:fper-dense}
对于有限并集 $E_m = \bigcup_{j \le m} B(q_j, 2^{-j})$，我们有 $P(E_m) \le \sum_{j \le m} 2\pi 2^{-j} < 2\pi$。其余部分满足 $|E \setminus E_m| \le \sum_{j > m} \pi 4^{-j} \to 0$。所以 $E_m \to E$，且由 @prop:fper-semicontinuous
$$ P(E) \le \liminf_{m \to \infty} P(E_m) \le 2\pi , \qquad |E| \le \sum_{j \ge 1} \pi 4^{-j} = \tfrac\pi3 . $$
但$E$是开的稠密集，所以它的拓扑边界是$\mathbb{R}^2 \setminus E$，面积无穷。它的约化边界的长度为有限值，不超过$2\pi$；Gauss-Green 公式只涉及这段长度。@fig:fper-dense展示了正方形内这个集合的前几个圆盘。
:::

::: figure fig:fper-dense {fig=n20-fper-dense width=0.85}
以正方形内某稠密集的点为圆心、半径为$2^{-j}$的圆盘，其中$j \ge 3$。图中只画了前十个圆盘，浅色点表示更多圆盘的圆心。所有其余圆盘的面积之和小于$10^{-7}$。所有圆盘的并集的闭包包含整个正方形。
:::

::: check chk:fper-gauss-green
1. 三个边界中，哪一个包含三角形的角点？
2. $E$和$F$是$\mathbb{R}^n$中的补集。@eq:fper-union的两边是什么？
3. 给出集合$E$在@ex:fper-dense中的拓扑边界上的一个点，该点位于$E^{(0)}$中。这样的点有很多吗？
:::
