---
title: 对称化
---

误差$P_N f - Pf$中含未知分布$P$。第一步用第二个样本代替$P$，并用随机符号比较两个样本。

设$\varepsilon_1, \ldots, \varepsilon_N$是与样本独立的随机符号。**对称化不等式**用带符号和$\sum_i \varepsilon_i f(X_i)$来给出误差的界。

::: definition def:vcu-rademacher (Rademacher 复杂度) {lean="none: Mathlib has no Rademacher complexity"}
对非空有界集$T \subset \mathbb{R}^N$，定义
$$ r(T) = \mathbb{E} \sup_{t \in T} \frac1N \sum_{i=1}^N \varepsilon_i t_i . $$ {#eq:vcu-average}
类$\mathcal{F}$对来自分布$P$的$N$个点样本的**Rademacher 复杂度**为$R_N(\mathcal{F}) = \mathbb{E} \, r(\mathcal{F}(X))$，其中$\mathcal{F}(X)$是向量$(f(X_1), \ldots, f(X_N))$的随机集合，$f \in \mathcal{F}$。
:::

所以$R_N(\mathcal{F})$是$\sup_f \frac1N \sum_i \varepsilon_i f(X_i)$的均值。当某个$f \in \mathcal{F}$能跟随符号的模式时，它较大。它从不为负，因为固定的$f$给出的均值为$0$。

::: theorem thm:vcu-symmetrization (对称化) {lean="none: Mathlib has no symmetrization inequality for a class of functions"}
设$\mathcal{F}$是一个满足上确界规则的类。则
$$ \mathbb{E} \sup_{f \in \mathcal{F}} (P_N f - Pf) \le 2 R_N(\mathcal{F}) , \qquad \mathbb{E} \sup_{f \in \mathcal{F}} \lvert P_N f - Pf \rvert \le 2 \, \mathbb{E} \sup_{f \in \mathcal{F}} \Big\lvert \frac1N \sum_{i=1}^N \varepsilon_i f(X_i) \Big\rvert . $$ {#eq:vcu-symmetrization}
另一方面，对中心化后的函数，
$$ \frac12 \, \mathbb{E} \sup_{f \in \mathcal{F}} \Big\lvert \frac1N \sum_{i=1}^N \varepsilon_i \big( f(X_i) - Pf \big) \Big\rvert \le \mathbb{E} \sup_{f \in \mathcal{F}} \lvert P_N f - Pf \rvert . $$ {#eq:vcu-desymmetrization}
:::

两个样本同分布时，无法分辨一对点中哪个来自第一个样本。证明中交换它们（@fig:vcu-symmetrization）。

::: figure fig:vcu-symmetrization {fig=p8-vcu-symmetrization width=0.9 panels=2}
八对$(X_i, X_i')$。（a）第一个样本（实心点）在上排，第二个样本（空心点）在下排。（b）对符号为$\varepsilon_i = -1$的点对交换后的同一批点。符号标在点对下方，彩色线连接被交换点对中的两点。两幅图具有相同的分布。
:::

::: proof
*上界。* 设$X_1', \ldots, X_N'$是另一个样本，服从分布$P$，与$X_i$和$\varepsilon_i$独立，经验测度为$P_N'$。设$\mathbb{E}'$表示仅对第二个样本取平均。则$Pf = \mathbb{E}' P_N' f$，所以$P_N f - Pf = \mathbb{E}'(P_N f - P_N' f) \le \mathbb{E}' \sup_g (P_N g - P_N' g)$。先对$f$取上确界，再对第一个样本取平均，得
$$ \mathbb{E} \sup_f (P_N f - Pf) \le \mathbb{E} \sup_f \frac1N \sum_{i=1}^N \big( f(X_i) - f(X_i') \big) . $$
交换$X_i$和$X_i'$不改变$2N$个点的联合分布，且使第$i$项的符号改变。所以对每种固定的符号选择，右边等于$\sup_f \frac1N \sum_i \varepsilon_i ( f(X_i) - f(X_i') )$的均值。现在对符号取平均。和的上确界不超过上确界之和，因此至多为
$$ \mathbb{E} \sup_f \frac1N \sum_{i=1}^N \varepsilon_i f(X_i) + \mathbb{E} \sup_f \frac1N \sum_{i=1}^N (-\varepsilon_i) f(X_i') = 2 R_N(\mathcal{F}) , $$
因为$-\varepsilon_i$也是随机符号。对绝对值做同样的步骤，可得第二个界。

*下界。* 令$g = f - Pf$，于是$\mathbb{E} \, g(X_i) = 0$。固定一个指标集$I$。对满足$i \notin I$的点$X_i$，$\sum_{i \le N} g(X_i)$的均值为$\sum_{i \in I} g(X_i)$。与第一部分一样，$\mathbb{E} \sup_f \lvert \sum_{i \in I} g(X_i) \rvert \le \mathbb{E} \sup_f \lvert \sum_{i \le N} g(X_i) \rvert$。对固定的符号，将这一结果用于$I = \{i : \varepsilon_i = 1\}$及其补集，两式相加后除以$N$。然后对符号取平均。
:::

下界需要中心化的函数。对于只含一个函数$f = 1$的类，误差$P_N f - Pf$为$0$，但$\mathbb{E} \lvert \frac1N \sum_i \varepsilon_i \rvert > 0$。

::: example ex:vcu-walk (半直线)
设$P$是$\mathbb{R}$上具有密度的分布，并设$\mathcal{F}$包含半直线$(-\infty, t]$的指示函数。以概率$1$，这些点互不相同。按递增顺序，它们的符号构成一个公平随机游走的步长$W_0 = 0, W_1, \ldots, W_N$，包含$k$个点的半直线给出和$W_k$。所以
$$ R_N(\mathcal{F}) = \frac1N \, \mathbb{E} \max_{0 \le k \le N} W_k . $$
对于$N = 100$，这等于$0.0750$，而@eq:vcu-symmetrization给出$\mathbb{E} \sup_t ( F_N(t) - F(t) ) \le 0.150$。由 Doob 的$L^2$不等式（@thm:mart-doob-lp），对每个$N$，都有$\mathbb{E} \max_k W_k \le 2 \sqrt N$，并且把$W_k$换成$\lvert W_k \rvert$后也成立。所以$D_N$的均值至多为$4/\sqrt N$，这与@fig:vcu-opening一致。
:::

最大误差的均值几乎刻画了每个样本的情况，因为改变一个点最多使误差变化$\frac1N$。

::: proposition prop:vcu-tail (误差接近其均值) {lean="none: Mathlib has an inequality of Azuma and Hoeffding, but no bounded differences inequality"}
设$\mathcal{F}$满足上确界规则，且对$f \in \mathcal{F}$有$0 \le f \le 1$。设$Z$为$\sup_f \lvert P_N f - Pf \rvert$或$\sup_f (P_N f - Pf)$。则对$t > 0$，
$$ \mathbb{P}(Z \ge \mathbb{E}Z + t) \le e^{-Nt^2/2} , \qquad \mathbb{P}(Z \le \mathbb{E}Z - t) \le e^{-Nt^2/2} . $$ {#eq:vcu-tail}
:::

证明来自@exr:vcu-tail，用到 Azuma–Hoeffding 不等式（@prop:mart-azuma）。由@thm:lsi-bounded-differences，指数$-2Nt^2$也是最优的，正如在@eq:vcu-one-set中对单集合的情形。

::: check chk:vcu-symmetrization
1. 求由两个函数$f = 1$和$f = -1$组成的类在$N = 2$时的$R_N(\mathcal{F})$。
2. 为什么$R_N(\mathcal{F} \cup \{0\})$最多为$\mathbb{E} \sup_{f \in \mathcal{F}} \lvert \frac1N \sum_i \varepsilon_i f(X_i) \rvert$？
3. 设$\mathcal{F}$包含$[0, 1]$的所有有限子集的指示函数，并设$P$为均匀分布。求$\sup_f \frac1N \sum_i \varepsilon_i f(X_i)$的均值。
:::
