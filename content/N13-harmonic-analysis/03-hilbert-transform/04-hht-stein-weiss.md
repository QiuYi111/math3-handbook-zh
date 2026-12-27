---
title: 一个精确定律
---

对于长度为 $1$ 的块 $E$，我们可以精确求解 $|H 1_E(x)| > \alpha$。在条件 $k = e^{\pi \alpha}$ 下，该条件为 $|x| > k |x - 1|$ 或 $|x| < \frac1k |x - 1|$。第一组是从 $\frac{k}{k + 1}$ 到 $\frac{k}{k - 1}$ 的区间，长度为 $\frac{2k}{k^2 - 1} = \frac{1}{\sinh \pi \alpha}$。第二组是关于 $\frac12$ 的镜像。因此测度为 $\frac{2}{\sinh \pi \alpha}$。斯坦因与韦伊斯发现，所有测度为 $1$ 的集合都给出相同的数值。

::: theorem thm:hht-stein-weiss (斯坦因-韦伊斯) {lean="none: Mathlib has no Hilbert transform"}
设$E \subseteq \mathbb{R}$为一个有限测度的可测集，且$\alpha > 0$。则
$$ |\{ x : |H 1_E(x)| > \alpha \}| = \frac{2 |E|}{\sinh \pi \alpha} . $$ {#eq:hht-stein-weiss}
:::

@fig:hht-stein-weiss比较三个集合。对于有限个区间的并集，该集合由两个多项式的根确定。只有根的和是关键，可从系数中读出。

::: proof
*第一步：有限并集。* 设$E$为$(a_i, b_i)$（$1 \le i \le n$）的并，其中$a_1 < b_1 < a_2 < \dots < b_n$。则$H 1_E = \frac1\pi \log |R|$，其中
$$ R(x) = \prod_{i=1}^n \frac{x - a_i}{x - b_i} = 1 + \sum_{i=1}^n \frac{c_i}{x - b_i} , \qquad c_i = (b_i - a_i) \prod_{j \ne i} \frac{b_i - a_j}{b_i - b_j} . $$ {#eq:hht-rational}
在每个含有$j \ne i$的因式中，两个差值符号相同，因此$c_i > 0$。故$R$在每个极点之间的区间上递减，且$R \to 1$对于$x \to \pm \infty$成立。令$k = e^{\pi \alpha} > 1$。

*集合$R > k$。* 设$b_{n+1} = \infty$。在$(b_i, b_{i+1})$上，函数$R$从$\infty$递减到$-\infty$；当$i = n$时，递减到$1$。在$(-\infty, b_1)$上，它小于$1$。因此，$\{R > k\}$是区间$(b_i, r_i)$的并，其中$r_i$是$R = k$在$(b_i, b_{i+1})$内的唯一根。$n$个数$r_i$就是该多项式的全部根。
$$ k \prod_i (x - b_i) - \prod_i (x - a_i) = (k - 1) x^n - \Big( k \sum_i b_i - \sum_i a_i \Big) x^{n-1} + \cdots . $$
所以 $\sum r_i = \frac{1}{k-1} \big( k \sum b_i - \sum a_i \big)$，以及
$$ |\{ R > k \}| = \sum_i (r_i - b_i) = \frac{1}{k - 1} \sum_i (b_i - a_i) = \frac{|E|}{k - 1} . $$ {#eq:hht-outside}

*集合$R < -k$。* 设$b_0 = -\infty$。同样地，它是区间$(s_i, b_i)$的并，其中$s_i$是$R = -k$在$(b_{i-1}, b_i)$内的唯一根。$s_i$是该多项式的根，该多项式为$k \prod (x - b_i) + \prod (x - a_i)$。因此$\sum s_i = \frac{1}{k + 1} \big( k \sum b_i + \sum a_i \big)$，且$|\{ R < -k \}| = \frac{|E|}{k + 1}$。

综合以上，得$|\{ H 1_E > \alpha \}| = |E| \big( \frac{1}{k-1} + \frac{1}{k+1} \big) = \frac{|E|}{\sinh \pi \alpha}$。由@eq:hht-symmetry可知，集合$\{ H 1_E < -\alpha \}$是$\{ H 1_{-E} > \alpha \}$的镜像，且$|-E| = |E|$。因此它有相同的测度。

*第二步：所有集合。* 设$|E| < \infty$，$n \ge 1$。由@exr:omeas-finite-union可知，存在有限个区间的并集$E_n$，满足$|E \mathbin{\triangle} E_n| \le \frac1n$。我们可以改动有限个点，使$E_n$具有第一步的形式。函数$u_n = 1_E - 1_{E_n}$满足$\lVert H u_n \rVert_2^2 = \lVert u_n \rVert_2^2 \le \frac1n$。对于$0 < \delta < \alpha$，由三角不等式得
$$ |\{ |H 1_{E_n}| > \alpha + \delta \}| - \frac{1}{n \delta^2} \le |\{ |H 1_E| > \alpha \}| \le |\{ |H 1_{E_n}| > \alpha - \delta \}| + \frac{1}{n \delta^2} , $$
因为 $|\{ |H u_n| > \delta \}| \le \frac{1}{n \delta^2}$。我们代入 $E_n$ 的公式，并令 $n \to \infty$，其中 $|E_n| \to |E|$。所以测度在 $\frac{2 |E|}{\sinh \pi (\alpha + \delta)}$ 和 $\frac{2 |E|}{\sinh \pi (\alpha - \delta)}$ 之间。现在 $\delta \to 0$。
:::

::: example ex:hht-law (一个长度为1的区间)
当$\alpha = \frac12$时，测度为$\frac{2}{\sinh (\pi / 2)} = 0.86907$；当$\alpha = 1$时，测度为$\frac{2}{\sinh \pi} = 0.17318$。当$E = [0, 1] \cup [2, 3]$、$\alpha = \frac12$时，测度为$2 \cdot 0.86907 = 1.73815$，与长度为$2$的一个区间相同。由证明可知，并且由于$R$在$E$内为负、在外面为正，在$E$内的部分测度为$\frac{2|E|}{e^{\pi \alpha} + 1}$，在外面的部分测度为$\frac{2|E|}{e^{\pi \alpha} - 1}$。镜像情形对$H 1_E < -\alpha$给出相同的划分。
:::

::: figure fig:hht-stein-weiss {fig=n13-hht-stein-weiss width=0.95}
三个测度为 $1$（细条）的集合 $E$，分别包含一个、三个和八个区间，每个集合下方是对应的厚条集合 $|H 1_E| > \frac12$（粗条）。在 $E$ 的每个端点处，各有一个粗条。每行中粗条的总长度为 $0.86907$。
:::

## 推论

由@eq:hmx-power可知，该定律对$H 1_E$的每个范数（@exr:hht-growth）都成立。它还是每个$q \ge 1$的受限弱类型（$(q, q)$）的界，因为$\alpha^q / \sinh \pi \alpha$在$\alpha > 0$上是有界的：
$$ \lVert H 1_E \rVert_{q, \infty} \le C_q |E|^{1/q} , \qquad C_q = \sup_{\alpha > 0} \alpha \Big( \frac{2}{\sinh \pi \alpha} \Big)^{1/q} . $$ {#eq:hht-restricted}
设$1 < p < \infty$，选取$q_0$和$q_1$，满足$1 < q_0 < p < q_1 < \infty$。则由@thm:hip-restricted可得，对$f \in S(\mathbb{R})$有$\lVert Hf \rVert_p \le C \lVert f \rVert_p$。这是@thm:hht-riesz的第三个证明。它只用到指示函数。

该定律确定了指示函数关于指数的问题。设$0 < |E| < \infty$，$c > 0$，并设$B$为有界集合。如同@eq:hmx-power中那样，
$$ \int_B e^{c |H 1_E|} \, dx = |B| + c \int_0^\infty e^{c \alpha} \, |\{ x \in B : |H 1_E(x)| > \alpha \}| \, d\alpha \le |B| + c \int_0^\infty e^{c \alpha} \min \Big( |B| , \frac{2 |E|}{\sinh \pi \alpha} \Big) \, d\alpha . $$
最后一个积分在$c < \pi$时是有限的。对于一个块和$c = \pi$，如果$B$在其内部包含该块的端点，则左边是无穷的。

::: check chk:hht-stein-weiss
1. 对于哪个$\alpha$，@eq:hht-stein-weiss中的测度等于$|E|$？
2. 设$E$和$F$是测度为$1$的不相交集合。$\{ |H 1_E + H 1_F| > \alpha \}$的测度是多少？
3. 为何定律对$|H(2 \cdot 1_E)|$不以相同形式成立？那么定律是什么？
:::
