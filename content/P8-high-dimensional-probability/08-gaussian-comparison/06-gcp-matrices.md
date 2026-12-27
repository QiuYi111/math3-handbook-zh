---
title: 取正确常数的高斯矩阵
---

设 $G$ 是一个 $m \times n$ 矩阵，其元素是独立的 $N(0, 1)$ 随机变量。第6章用网来界定它的奇异值，涉及的常数如 $6$ 和 $12$。比较之后得到常数 $1$。极值奇异值为（@eq:rmn-extreme）
$$ s_1(G) = \max_{\lvert x \rvert = 1} \max_{\lvert y \rvert = 1} \langle G x, y \rangle , \qquad s_n(G) = \min_{\lvert x \rvert = 1} \max_{\lvert y \rvert = 1} \langle G x, y \rangle \quad (m \ge n) , $$ {#eq:gcp-minmax}
其中$x \in \mathbb{R}^n$和$y \in \mathbb{R}^m$。我们比较使用$mn$个高斯数的变量$\langle Gx, y \rangle$，与仅使用$n + m$个高斯数的变量。

::: lemma lem:gcp-product (成对点上的两个过程) {lean="none: a computation for the two theorems below"}
设$G$、$\gamma \sim N(0, 1)$，以及$\mathbb{R}^n$中的标准高斯向量$g$和$\mathbb{R}^m$中的$h$相互独立。对$x \in \mathbb{R}^n$和$y \in \mathbb{R}^m$，令
$$ A_{xy} = \langle G x, y \rangle + \lvert x \rvert \lvert y \rvert \gamma , \qquad B_{xy} = \lvert y \rvert \langle g, x \rangle + \lvert x \rvert \langle h, y \rangle . $$ {#eq:gcp-product}
则对一切$(x, y)$都有$\mathbb{E} A_{xy}^2 = \mathbb{E} B_{xy}^2$。对所有$\mathbb{E} A_{xy} A_{x'y'} \ge \mathbb{E} B_{xy} B_{x'y'}$对都成立，当且仅当$x = x'$或$y = y'$时取等号。
:::

::: proof
$G$的项给出$\mathbb{E} \langle Gx, y \rangle \langle G x', y' \rangle = \sum_{i,j} y_i x_j y'_i x'_j = \langle x, x' \rangle \langle y, y' \rangle$。所以
$$ \mathbb{E} A_{xy} A_{x'y'} - \mathbb{E} B_{xy} B_{x'y'} = \big( \lvert x \rvert \lvert x' \rvert - \langle x, x' \rangle \big) \big( \lvert y \rvert \lvert y' \rvert - \langle y, y' \rangle \big) . $$
由 Cauchy–Schwarz 不等式，两个因子都至少为$0$。第一个在$x = x'$时为$0$，第二个在$y = y'$时为零。
:::

我们用 $a_k = \mathbb{E} \lvert g^{(k)} \rvert$ 表示标准高斯向量 $g^{(k)}$ 在 $\mathbb{R}^k$ 中的平均长度。由 @eq:rvd-mean-length 得 $a_k = \sqrt2 \, \Gamma(\frac{k+1}2) / \Gamma(\frac k2)$。我们有 $a_k \le \sqrt k$，且差值 $\sqrt k - a_k$ 随 $k$ 的增大而减小（@exr:gcp-mean-length）。

::: theorem thm:gcp-gaussian-matrix (高斯矩阵的奇异值) {lean="none: not in Mathlib"}
设 $G$ 是一个具有独立 $N(0, 1)$ 元素的 $m \times n$ 矩阵。则 $\mathbb{E} s_1(G) \le a_m + a_n \le \sqrt m + \sqrt n$。若 $m \ge n$，则
$$ \sqrt m - \sqrt n \le a_m - a_n \le \mathbb{E} s_n(G) \le \mathbb{E} s_1(G) \le \sqrt m + \sqrt n . $$ {#eq:gcp-gaussian-matrix}
每个事件$s_1(G) \ge \sqrt m + \sqrt n + \tau$，以及在$m \ge n$时的$s_n(G) \le \sqrt m - \sqrt n - \tau$，对$\tau \ge 0$的概率都至多为$e^{-\tau^2/2}$。
:::

::: proof
设$E \subseteq S^{n-1}$和$F \subseteq S^{m-1}$都是有限非空集。由@lem:gcp-product和@thm:gcp-slepian，
$$ \mathbb{E} \max_{x \in E, y \in F} \langle Gx, y \rangle = \mathbb{E} \max_{x \in E, y \in F} A_{xy} \le \mathbb{E} \max_{x \in E, y \in F} B_{xy} \le \mathbb{E} \lvert g \rvert + \mathbb{E} \lvert h \rvert = a_n + a_m . $$
第一步中，我们消去了公共项$\gamma$，它的均值为$0$。让$E$和$F$分别趋近于球面上的可数稠密子集。由@prop:gcp-suprema可知，左边趋于$\mathbb{E} s_1(G)$。

对于下界，我们使用@thm:gcp-gordon，结合行$x \in E$和列$y \in F$。表格$B$在该定理中扮演$X$的角色，而$A$扮演$Y$的角色。方差一致。在每一行内部$x = x'$，距离也一致。对于两行，$A$的协方差至少等于$B$的协方差，因此$B$的距离至少等于$A$的距离。这即是假设3。故
$$ \mathbb{E} \min_{x \in E} \langle g, x \rangle + \mathbb{E} \max_{y \in F} \langle h, y \rangle = \mathbb{E} \min_{x \in E} \max_{y \in F} B_{xy} \le \mathbb{E} \min_{x \in E} \max_{y \in F} \langle Gx, y \rangle . $$ {#eq:gcp-gordon-finite}
让$E$和$F$如前所述趋近。对每个矩阵$G$，函数$(x, y) \mapsto \langle Gx, y \rangle$在紧集$S^{n-1} \times S^{m-1}$上一致连续，因此这些随机变量收敛到完整球面上的随机变量。它们分别被$\lVert G \rVert_F$、$\lvert g \rvert$和$\lvert h \rvert$控制，由控制收敛定理得$-a_n + a_m \le \mathbb{E} s_n(G)$。由于$\sqrt k - a_k$递减，$\sqrt m - a_m \le \sqrt n - a_n$成立，这正是@eq:gcp-gaussian-matrix中的第一个不等式。

对于尾部，我们使用$\lvert s_i(G) - s_i(G') \rvert \le \lVert G - G' \rVert \le \lVert G - G' \rVert_F$（@lem:weyl-singular）。因此$s_1$和$s_n$作为$mn$个元素的函数是$1$-Lipschitz的，且@thm:lsi-herbst将$\mathbb{P}(s_1 \ge \mathbb{E} s_1 + \tau)$和$\mathbb{P}(s_n \le \mathbb{E} s_n - \tau)$界定在$e^{-\tau^2/2}$以内。
:::

@fig:gcp-matrices显示了接近两个边界处的奇异值。对于$m = 1{,}000$和$n = 100$，从$21.6$到$41.6$的区间在每侧扩展$3$，这一区间以至少$1 - 2 e^{-9/2} \ge 0.97$的概率包含所有奇异值。

::: figure fig:gcp-matrices {fig=p8-gcp-matrices width=0.85}
这些点表示：当$m$取$100$到$1{,}300$之间的$13$个值时，对应的每个高斯$m \times 100$矩阵的极值奇异值。实线为$\sqrt m + \sqrt{100}$和$\sqrt m - \sqrt{100}$，虚线为$\sqrt m$。
:::

## 切伟特不等式 {#sec:gcp-chevet}

上界的证明只用到点的长度，因此对其他集合也适用。对有界非空集合$S$，我们记$r(S) = \sup_{y \in S} \lvert y \rvert$。

::: theorem thm:gcp-chevet (切伟特不等式) {lean="none: not in Mathlib"}
设$T \subseteq \mathbb{R}^n$和$S \subseteq \mathbb{R}^m$有界且非空。假设两个集合都包含点$0$，或者每个集合都位于以$0$为中心的球面上。则
$$ \mathbb{E} \sup_{x \in T, \, y \in S} \langle Gx, y \rangle \le r(S) \, \mathbb{E} \sup_{x \in T} \langle g, x \rangle + r(T) \, \mathbb{E} \sup_{y \in S} \langle h, y \rangle . $$ {#eq:gcp-chevet}
:::

这是**切伟特不等式**。对两个范数的单位球，它界定随机线性映射的平均范数。对其他集合，右边的上确界可能为负，这时证明中的最后一步估计就不成立。

::: proof
对有限集$E \subseteq T$和$F \subseteq S$，令$M = \max_{E \times F} \langle Gx, y \rangle$，并令$(x^*, y^*)$为固定列表中的$E \times F$中首次达到该值的一对。这一对是$G$的函数，因此与$\gamma$无关。所以$\mathbb{E} \lvert x^* \rvert \lvert y^* \rvert \gamma = 0$，且
$$ \mathbb{E} M = \mathbb{E} \big( \langle G x^*, y^* \rangle + \lvert x^* \rvert \lvert y^* \rvert \gamma \big) \le \mathbb{E} \max_{E \times F} A_{xy} \le \mathbb{E} \max_{E \times F} B_{xy} $$
由@lem:gcp-product和@thm:gcp-slepian得。其次，$B_{xy} \le \lvert y \rvert \sup_T \langle g, x \rangle + \lvert x \rvert \sup_S \langle h, y \rangle$。若$0 \in T$和$0 \in S$，则两个上确界都至少为$0$，且这个值至多为$r(S) \sup_T \langle g, x \rangle + r(T) \sup_S \langle h, y \rangle$。若集合位于球面上，则$\lvert x \rvert = r(T)$和$\lvert y \rvert = r(S)$，同样的界也成立。取期望，再对$E$和$F$取上确界（@eq:gcp-sup-finite）。
:::

::: check chk:gcp-matrices
1. @thm:gcp-chevet中哪些集合$T$和$S$给出$G$最大元素的期望？又得到哪个界？
2. 为什么@thm:gcp-gaussian-matrix中的上界不需要$m \ge n$？
:::
