---
title: 函数类
---

取值多于两个的函数类没有增长函数。但@thm:vcu-symmetrization对它成立，而且我们可以直接界定$R_N(\mathcal{F})$。

::: proposition prop:vcu-linear-functions (线性函数) {lean="none: Mathlib has no Rademacher complexity"}
设$B, R > 0$，$P$是$\mathbb{R}^n$上的分布，且几乎必然有$\lvert X_1 \rvert \le R$。设$\mathcal{F}$是满足$\lvert w \rvert \le B$的函数$x \mapsto \langle w, x \rangle$组成的类。则
$$ R_N(\mathcal{F}) \le \frac{BR}{\sqrt N} . $$ {#eq:vcu-linear-functions}
:::

::: proof
设$v = \sum_i \varepsilon_i X_i$。$\langle w, v \rangle$在$\lvert w \rvert \le B$上的上确界为$B \lvert v \rvert$，且当$v \ne 0$时，$w = Bv/\lvert v \rvert$达到该值。对于固定的样本，符号相互独立，均值为$0$，因此$\mathbb{E} \lvert v \rvert^2 = \sum_i \lvert X_i \rvert^2 \le NR^2$。由柯西-施瓦茨不等式得$\mathbb{E} \lvert v \rvert \le R \sqrt N$。故有$R_N(\mathcal{F}) = \frac BN \mathbb{E} \lvert v \rvert \le BR/\sqrt N$。
:::

这个界里没有出现维数 $n$。半空间族 $\{\langle w, x \rangle > 0\}$ 的 VC 维是 $n$。当 $n \ge N$ 时，@thm:vcu-uniform 对这族半空间给不出有用的结论。

一个决策使用$\langle w, x \rangle$的函数，例如成本。对于Lipschitz函数，符号和的增长不超过其常数。下面的向量$t$是函数在样本点上的取值。

::: theorem thm:vcu-contraction (压缩原理) {lean="none: not in Mathlib"}
设$T \subset \mathbb{R}^N$有界且非空，且$\varphi_1, \ldots, \varphi_N \colon \mathbb{R} \to \mathbb{R}$满足对所有$u, v$成立$\lvert \varphi_i(u) - \varphi_i(v) \rvert \le \ell \lvert u - v \rvert$，其中有一个$\ell > 0$。

1. 始终
$$ \mathbb{E} \sup_{t \in T} \sum_{i=1}^N \varepsilon_i \varphi_i(t_i) \le \ell \; \mathbb{E} \sup_{t \in T} \sum_{i=1}^N \varepsilon_i t_i . $$ {#eq:vcu-contraction}
2. 若对所有$i$都有$\varphi_i(0) = 0$，则
$$ \mathbb{E} \sup_{t \in T} \Big\lvert \sum_{i=1}^N \varepsilon_i \varphi_i(t_i) \Big\rvert \le 2 \ell \; \mathbb{E} \sup_{t \in T} \Big\lvert \sum_{i=1}^N \varepsilon_i t_i \Big\rvert . $$ {#eq:vcu-contraction-two}
:::

这是**Rademacher平均的压缩原理**。证明每次改变一个坐标（@fig:vcu-contraction）。对一个符号取平均，是两点$s, t \in T$上的上确界，Lipschitz条件在那里适用。

::: figure fig:vcu-contraction {fig=p8-vcu-contraction width=0.9 panels=2}
(a) 平面上的一个含九个点的集合$T$。(b) 点集$\varphi(T)$，由点$(\varphi(t_1), \varphi(t_2))$（其中$\varphi(u) = \lvert u \rvert$）构成。虚线显示每个集合上$\pm t_1 \pm t_2$的最大值。它们在四种符号选择下的平均值分别为$1.725$和$0.85$。
:::

::: proof
除以$\ell$，以便取$\ell = 1$。

*第一部分。* 固定除$\varepsilon_1$外的所有符号，令$a(t)$为其余各项之和，它是$T$上的有界函数。则对$\varepsilon_1$取平均得
$$ \mathbb{E} \sup_{t \in T} \big( a(t) + \varepsilon_1 \varphi_1(t_1) \big) = \frac12 \sup_{s, t \in T} \big( a(s) + a(t) + \varphi_1(s_1) - \varphi_1(t_1) \big) \le \frac12 \sup_{s, t \in T} \big( a(s) + a(t) + \lvert s_1 - t_1 \rvert \big) . $$
最后一个表达式在交换$s$和$t$后不变。因此可以去掉绝对值，它等于$\mathbb{E} \sup_{t \in T} ( a(t) + \varepsilon_1 t_1 )$。再对其他符号取平均。这把$\varphi_1(t_1)$替换为$t_1$。同样，依次替换坐标$2, \ldots, N$。

*第二部分。* 设$T_0 = T \cup \{0\}$。由于$\varphi_i(0) = 0$，$\sum_i \varepsilon_i \varphi_i(t_i)$在$T_0$上的上确界非负，$\sum_i (-\varepsilon_i) \varphi_i(t_i)$也是如此。因此绝对值在$T$上的上确界至多为这两者之和。它们有相同的平均值。由第一部分（应用于$T_0$），@eq:vcu-contraction-two的左边至多为$2 \, \mathbb{E} \sup_{t \in T_0} \sum_i \varepsilon_i t_i$，而它不超过右边。
:::

在第二部分中，$0$处的条件是必需的。取$T = \{0\}$、$\varphi_i = 1$时，右边为$0$，而左边则不是。对于类$\mathcal{F}$和$\ell$-Lipschitz函数$\varphi$，第一部分应用于每个样本，可得$R_N(\varphi \circ \mathcal{F}) \le \ell R_N(\mathcal{F})$。

::: example ex:vcu-margin (带间隔的决策)
数据是成对的$(X_i, Y_i)$，其中$\lvert X_i \rvert \le 1$且$Y_i = \pm 1$。对于向量$w$（其中$\lvert w \rvert \le 1$），规则规定：若$\langle w, x \rangle > 0$，则$+1$，否则$-1$。若该规则在$(x, y)$处出错，则$y \langle w, x \rangle \le 0$。给定间隔$\gamma > 0$，令$\varphi(u) = 1$（当$u \le 0$时），$\varphi(u) = 1 - u/\gamma$（当$0 \le u \le \gamma$时），$\varphi(u) = 0$（当$u \ge \gamma$时）。该函数是$\frac1\gamma$-Lipschitz的，且$\mathbf{1}_{u \le 0} \le \varphi(u) \le \mathbf{1}_{u < \gamma}$（@fig:vcu-margin）。

对于固定数据，变量$\varepsilon_i Y_i$是独立的随机符号，因此函数$(x, y) \mapsto y \langle w, x \rangle$的Rademacher复杂度等于@prop:vcu-linear-functions的。若@eq:vcu-contraction且@thm:vcu-symmetrization，则
$$ \mathbb{E} \sup_{\lvert w \rvert \le 1} \Big( \mathbb{P}\big( Y \langle w, X \rangle \le 0 \big) - \frac1N \#\big\{ i : Y_i \langle w, X_i \rangle < \gamma \big\} \Big) \le \frac{2}{\gamma \sqrt N} , $$ {#eq:vcu-margin}
其中$(X, Y)$是新的点对，$\mathbb{P}$是它在固定$w$下的分布。（上确界可测，因为它对数据上半连续。）当$\gamma = 0.1$且$N = 40{,}000$时，右边恒为$0.1$，与维数无关。样本中满足$Y_i \langle w, X_i \rangle < 0.1$的点很少的规则，平均而言对新点也出错很少。
:::

::: figure fig:vcu-margin {fig=p8-vcu-margin width=0.9 panels=2}
(a) 单位圆盘内满足$Y_i = 1$的点（实心点）和满足$Y_i = -1$的点（空心点），直线$\langle w, x \rangle = 0$（粗线），以及当$\gamma = 0.2$时的直线$\langle w, x \rangle = \pm \gamma$（虚线）。(b) 函数$\varphi$（粗线）介于$u \le 0$和$u < \gamma$的指示函数（细线）之间。(b)图不按比例绘制。
:::

::: check chk:vcu-functions
1. 用$N = 1$、$T = \{-1, 1\}$和$\varphi(u) = \lvert u \rvert$证明@eq:vcu-contraction两边可以不同。
2. 设$\mathcal{F}$是由满足$\lvert w \rvert \le B$且$\lvert b \rvert \le b_0$的函数$\langle w, x \rangle + b$组成的类。给出$R_N(\mathcal{F})$的界。
3. 在@eq:vcu-margin中，当$\gamma \to 0$发生时会怎样？
:::
